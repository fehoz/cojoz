# kidik

kidik checks repositories for vendored third-party code without the original licence file.

## Why
Copying a library into `vendor/` usually requires keeping its licence. It is easy to copy only the source files. The check looks for each vendored folder's licence.

## Install
```sh
pipx install kidik
```

## Usage
```sh
kidik vendor/
kidik --dirs third_party,external
```
```python
import kidik

report = kidik.vendored_without_license("vendor")
if report.findings:
    raise SystemExit(report.summary())
```
kidik exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `kidik vendor/` on a project that has the mistake:
```
vendor/tinyjson/: no LICENSE, COPYING or NOTICE file
```

## Options
| Flag | What it does |
|---|---|
| `--dirs LIST` | folders that hold vendored code |
| `--json` | output findings as JSON |
| `--identify` | name the licence of found files |

## In CI
A first run of kidik on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Most teams run kidik as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: kidik
      name: kidik
      entry: kidik vendor/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.kidik]`, so local runs and CI use the same settings.
```toml
[tool.kidik]
dirs = "third_party,external"
json = true
identify = true
```

## Limits
It cannot tell where code was copied from.
