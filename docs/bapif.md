# bapif

bapif is a linter that checks `package.json` files for an `exports` map that leaves out files the package's own docs import.

## Why
Once `exports` is set, any subpath not listed is blocked for consumers. A library that documents `import x from "lib/utils"` then breaks for users with an ERR_PACKAGE_PATH_NOT_EXPORTED error. The check compares exports with the built files and the README.

## Install
```sh
pnpm add -D bapif
```

## Usage
```sh
bapif .
bapif --readme docs/usage.md packages/core
```
```typescript
import { exportGaps } from "bapif";

for (const f of await exportGaps(".")) {
  console.warn(f.rule, f.location, f.message);
}
```
When bapif detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `bapif .` meets this mistake, the report reads:
```
package.json: subpath "./utils" is imported in README.md:44 but not listed in exports
```

## Options
| Flag | What it does |
|---|---|
| `--readme FILE` | file to scan for documented imports |
| `--json` | output findings as JSON |
| `--types` | also require a types condition for each entry |

## In CI
bapif is quick enough to run on every push, and it only reads files, so it never changes what it audits. Because it only parses the files, bapif gives the same answer on a laptop and on a build server.
```yaml
- name: bapif
  run: bapif .
```

## Configuration
Defaults can live in a `.bapifrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "readme": "docs/usage.md",
  "json": true,
  "types": true
}
```

## Limits
It checks static import strings only. Conditions are evaluated for node and default.
