# ronep

ronep is a linter that detects Python string literals with escapes like `"\d"` that should be raw strings.

## Why
Invalid escapes now raise a SyntaxWarning and will become errors. In regex patterns they also change meaning, so `"\b"` matches a backspace instead of a word boundary. The check suggests the raw-string form.

## Install
```sh
pipx install ronep
```

## Usage
```sh
ronep src/
ronep --fix .
```
```python
import ronep

report = ronep.invalid_escapes("src")
if report.findings:
    raise SystemExit(report.summary())
```
A non-zero exit from ronep means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `ronep src/` meets this mistake, the report reads:
```
src/parse.py:12  "\d+\.\d+" contains invalid escape "\d"; use r"\d+\.\d+"
```

## Options
| Flag | What it does |
|---|---|
| `--fix` | add the r prefix when it is safe |
| `--regex-only` | only check strings passed to re functions |
| `--json` | output findings as JSON |

## In CI
ronep works well as one step among other linters, because it checks a single thing and says exactly where. ronep is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
- name: ronep
  run: ronep src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.ronep]`, so local runs and CI use the same settings.
```toml
[tool.ronep]
fix = true
regex_only = true
json = true
```

## Limits
Bytes literals are checked too. Docstrings with backslashes are reported but never fixed.
