# nisoz

nisoz checks Travis CI and similar YAML files for `script` steps chained with `&&` across multiple list items by mistake.

## Why
Each list item runs as its own command, and a trailing `&&` at the end of an item is a syntax error in some runners. In others the next item runs even after a failure. The check marks the risky lines.

## Install
```sh
npm install -g nisoz
```

## Usage
```sh
nisoz .travis.yml
nisoz ci/*.yml
```
```javascript
import { danglingAnd } from "nisoz";

const report = await danglingAnd(".travis.yml");
process.exitCode = report.findings.length ? 1 : 0;
```
nisoz returns 1 whenever it detects problems, so shell pipelines can stop on its findings. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `nisoz .travis.yml` meets this mistake, the report reads:
```
.travis.yml:22  script item ends with "&&"; the next list item is not part of this command
```

## Options
| Flag | What it does |
|---|---|
| `--runner NAME` | apply travis, appveyor or generic rules |
| `--fix` | join the item with the next one |
| `--json` | output findings as JSON |

## In CI
nisoz needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run nisoz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: nisoz
      name: nisoz
      entry: nisoz .travis.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.nisozrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "fix": true,
  "json": true
}
```

## Limits
It checks only list-style script keys. Multi-line block scalars are passed through as valid shell.
