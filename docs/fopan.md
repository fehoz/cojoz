# fopan

fopan is a linter that detects `.properties` files with keys that differ only in case or trailing whitespace.

## Why
Java properties keep trailing spaces in keys and values, which is rarely intended. A key like `db.url ` with a trailing space looks identical to `db.url` in review. The program then reads a null and the problem gets blamed on the environment.

## Install
```sh
pip install fopan
```

## Usage
```sh
fopan src/main/resources/
fopan --check-values app.properties
```
```python
from fopan import suspicious_keys

for f in suspicious_keys("app.properties"):
    print(f"{f.path}:{f.line} {f.message}")
```
fopan exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Running `fopan src/main/resources/` on a tree with this mistake prints a line like:
```
application.properties:12  key "db.url " has trailing whitespace; lookups for "db.url" will miss it
```

## Options
| Flag | What it does |
|---|---|
| `--check-values` | also flag trailing whitespace in values |
| `--case` | flag keys that differ only in letter case |
| `--fix` | trim trailing whitespace from keys |

## In CI
Most teams run fopan as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Point fopan at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- name: fopan
  run: fopan src/main/resources/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.fopan]`, so local runs and CI use the same settings.
```toml
[tool.fopan]
check_values = true
case = true
fix = true
```

## Limits
Unicode escapes are decoded before comparison. Multi-line values with backslash continuation are supported, but odd mixes of separators are not.
