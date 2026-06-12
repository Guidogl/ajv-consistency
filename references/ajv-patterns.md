# Ajv patterns — deep reference

Target: Ajv 8 in Node.js. Read this when a SKILL.md rule needs justification or Ajv's
behavior seems inconsistent.

## 1. Dialect ↔ entry point matrix

| Schema declares | Instantiate | Notes |
| --- | --- | --- |
| `"$schema": "http://json-schema.org/draft-07/schema#"` (or none, by convention) | `new Ajv()` from `"ajv"` | the default export |
| `"https://json-schema.org/draft/2020-12/schema"` | `new Ajv2020()` from `"ajv/dist/2020"` | prefixItems, unevaluated*, dynamic refs |
| `"https://json-schema.org/draft/2019-09/schema"` | `new Ajv2019()` from `"ajv/dist/2019"` | |
| draft-04 (legacy APIs) | `ajv-draft-04` package | or migrate the schema |
| JSON Type Definition | `"ajv/dist/jtd"` | different language entirely |

- A mismatch doesn't always throw: outside strict mode, unknown keywords are **ignored**,
  so a 2020-12 schema under draft-07 Ajv silently under-validates. Always set `$schema`
  in schema files; always match the entry point.
- One Ajv instance can hold one dialect family; needing both 07 and 2020-12 in a service
  means two instances.
- ESM: `import Ajv from "ajv"` works; for the dist entry points the default-export
  interop can require `new Ajv2020.default()` depending on tsconfig/module mode —
  if `... is not a constructor` appears, that's why.

## 2. Options that matter

```js
const ajv = new Ajv2020({
  allErrors: true,        // collect every error (human reporting)
  strict: true,           // default; keep it
  // mutation flags — opt-in with intent:
  useDefaults: false,     // true → writes schema defaults INTO data
  coerceTypes: false,     // true/"array" → rewrites types IN data
  removeAdditional: false // true/"all"/"failing" → deletes keys FROM data
});
```

- **Strict mode** flags schema *authoring* problems at compile time: unknown keywords,
  `type` inconsistent with sibling keywords, overlooked tuple lengths
  (`strictTuples`), ignored `items` next to `prefixItems`, etc. Relax narrowly
  (`strictSchema: false` for one known-extension schema, `strictTuples: "log"`),
  never globally by reflex.
- **Mutation flags** operate during validation:
  - `useDefaults: true` fills missing properties from `default` (objects/arrays
    only at usable positions) — convenient for configs; document that validation
    *changes* the object.
  - `coerceTypes: true` converts between scalars (`"5"`→5, `1`→true);
    `"array"` additionally wraps/unwraps single values. Query-string territory.
  - `removeAdditional`: `true` removes properties failing `additionalProperties:
    false`; `"all"` strips anything undeclared; `"failing"` also removes
    failing-schema props. Composition hazard: inside `anyOf`/`oneOf` it can delete
    fields one branch needed — validate against the combined schema only, or
    strip via an explicit pick step instead.
- `verbose: true` includes `schema`/`data` in errors (debugging only — leaks data into
  logs).
- `$data: true` enables `$data` references (cross-field comparisons) — a deliberate
  feature flag.

## 3. Compile / register / reuse

```js
// Pattern A: compile what you call directly, addSchema what's only $ref'd
ajv.addSchema(addressSchema);            // has $id
const validateOrder = ajv.compile(orderSchema);   // $ref: "address.json#/..."

// Pattern B: register everything, fetch by $id/key
ajv.addSchema([a, b, c]);
const v = ajv.getSchema("https://example.com/schemas/order.json");

// Updating a schema in a long-lived process
ajv.removeSchema("https://example.com/schemas/order.json");
ajv.addSchema(newOrderSchema);
```

- `$ref` resolution is by `$id` URI math — relative refs resolve against the schema's
  `$id`; no network fetching ever happens (unresolved refs throw "can't resolve
  reference"). Register every referenced schema up front.
- `addSchema` does **not** compile immediately (lazy on first use); `compile` does.
  Both throw on duplicate `$id` — hence the remove-then-add for hot swaps.
- Startup-compile pattern: compile all validators when the module loads so schema
  errors crash deploy, not first traffic.
- `ajv.validate(schema, data)` (schema object each call) recompiles unless the schema
  object is *identical by reference* — another reason for the compile-once pattern.

## 4. Error anatomy

```js
{
  instancePath: "/items/0/price",     // where in the DATA (JSON Pointer)
  schemaPath: "#/properties/items/items/properties/price/minimum",
  keyword: "minimum",
  params: { limit: 0 },                // keyword-specific machine data
  message: "must be >= 0"
}
```

- `instancePath` is `""` for root errors — display as `/`.
- `params` is the programmatic half (`{ missingProperty }` for `required`,
  `{ additionalProperty }` for additionalProperties, `{ allowedValues }` for enum) —
  build UX messages from params, not by parsing `message`.
- `oneOf`/`anyOf` failures produce an error *per branch* plus the combinator error;
  group by `instancePath` and prefer the deepest paths when summarizing.
- `ajv-errors` package adds `errorMessage` keyword for custom per-keyword/per-property
  messages (requires `allErrors: true`).
- Copy-out rule, again: `const errors = validate.errors ?? []` immediately after the
  call; the array is replaced on the next invocation of *that same function*.

## 5. Formats

```js
const addFormats = require("ajv-formats");
addFormats(ajv);                          // all standard formats
addFormats(ajv, ["email", "uri", "date-time"]);  // or a subset
ajv.addFormat("sku", /^[A-Z]{2}-\d{6}$/);        // custom
```

- Standard set includes: `date`, `time`, `date-time`, `duration`, `email`, `hostname`,
  `ipv4`, `ipv6`, `uri`, `uri-reference`, `uuid`, `regex`, `json-pointer`, int/float
  ranges (`int32`...). 
- In 2020-12, `format` is *annotation* by spec; Ajv (with ajv-formats) enforces it —
  that's a deliberate, useful deviation; don't be surprised that other validators may
  not.
- Test one negative per format you rely on (`"not-an-email"` fails) — it catches both
  missing addFormats and dialect surprises in CI.

## 6. TypeScript integration

```ts
import Ajv, { JSONSchemaType } from "ajv";

interface Order { id: string; qty: number; note?: string }

const schema: JSONSchemaType<Order> = {
  type: "object",
  properties: {
    id: { type: "string" },
    qty: { type: "integer", minimum: 1 },
    note: { type: "string", nullable: true },
  },
  required: ["id", "qty"],
  additionalProperties: false,
};

const validate = ajv.compile(schema);    // validate: ValidateFunction<Order>
if (validate(data)) {
  data.qty;                              // data narrowed to Order
}
```

- `JSONSchemaType` requires `nullable: true` for optionals (Ajv's TS convention) and
  forces required/properties agreement — schema-type drift becomes a compile error.
- The compiled function is a type guard — no casting after a passing validation.

## 7. Standalone compilation (production hardening)

```js
const standaloneCode = require("ajv/dist/standalone").default;
const code = standaloneCode(ajv, validateOrder);   // JS source string
require("fs").writeFileSync("validate-order.cjs", code);
// runtime: const validateOrder = require("./validate-order.cjs");
```

Generates dependency-light validator modules at build time: no runtime compilation, no
`unsafe-eval` CSP issues, faster cold starts. Requires `code: { source: true }` in the
Ajv options at generation time.

## 8. Review checklist

1. Entry point vs `$schema` dialect mismatch.
2. `compile` (or object-form `ajv.validate`) inside handlers/loops.
3. No `addFormats` while schemas use `format`.
4. `validate.errors` read late, unconditionally, or not copied.
5. `strict: false` blanket; unknown-keyword warnings ignored.
6. `removeAdditional`/`coerceTypes`/`useDefaults` enabled implicitly or undocumented;
   removeAdditional × oneOf compositions.
7. Multiple Ajv instances created ad hoc; duplicate `$id` errors patched with
   re-instantiation instead of registration discipline.
8. Untrusted schema compilation; `verbose: true` in production logs.
