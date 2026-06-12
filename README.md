# ajv-consistency

[![skills.sh](https://skills.sh/b/guidogl/ajv-consistency)](https://skills.sh/guidogl/ajv-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![Ajv](https://img.shields.io/badge/Ajv-8.x-23C8D2)](https://ajv.js.org)

An agent skill that makes generated ajv code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

Ajv 8 split dialects across entry points and moved formats to a separate package, so generated code validates against the wrong draft, silently skips format checks, recompiles schemas per request, and reads `validate.errors` after they've been overwritten. This skill pins the canonical setup and catalogs the strict-mode and mutation (`useDefaults`/`coerceTypes`) behaviors you must opt into knowingly.

## Install

**skills.sh**

```bash
npx skills add guidogl/ajv-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/ajv-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/ajv-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
