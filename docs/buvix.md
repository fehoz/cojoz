# buvix

buvix is a validator that detects CSS custom properties used with `var()` but never defined.

## Why
A missing variable falls back to the initial value, which often means transparent or zero. The page looks slightly broken in ways that are hard to trace. The check lists every undefined name.

## Install
```sh
pnpm add -D buvix
```

## Usage
```sh
buvix src/styles
buvix --tokens tokens.css dist/
```
```javascript
const { undefinedVars } = require("buvix");

const findings = await undefinedVars("src/styles");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
buvix exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `buvix src/styles` that catches the mistake shows:
```
src/styles/card.css:12  var(--space-md) is not defined in any stylesheet
```

## Options
| Flag | What it does |
|---|---|
| `--tokens FILE` | extra files that define variables |
| `--json` | output findings as JSON |
| `--fallback-ok` | accept uses with a fallback value |

## In CI
Running buvix in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Most teams run buvix as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: buvix
      name: buvix
      entry: buvix src/styles
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.buvixrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "tokens": "tokens.css",
  "json": true,
  "fallback_ok": true
}
```

## Limits
Variables set by JavaScript at run time are not known.
