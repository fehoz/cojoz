# vusil

vusil is a linter that detects SQL queries that use `SELECT *` in views and application query files.

## Why
Views built with `SELECT *` freeze the column list at creation time in many databases. Adding a column to the base table then silently does not show up, or breaks column order. Explicit lists avoid both problems.

## Install
```sh
python -m pip install --user vusil
```

## Usage
```sh
vusil sql/views
vusil --include-queries queries/
```
```python
from pathlib import Path
from vusil import star_selects

problems = list(star_selects(Path("sql/views")))
print(len(problems), "problems")
```
A non-zero exit from vusil means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
When `vusil sql/views` meets this mistake, the report reads:
```
sql/views/active_users.sql:2  CREATE VIEW uses SELECT *; column list is fixed at creation time
```

## Options
| Flag | What it does |
|---|---|
| `--include-queries` | also flag SELECT * in plain query files |
| `--allow-exists` | accept SELECT * inside EXISTS subqueries |
| `--json` | output findings as JSON |

## In CI
vusil is quick enough to run on every push, and it only reads files, so it never changes what it audits. vusil works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
vusil:
  stage: test
  script:
    - vusil sql/views
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.vusil]`, so local runs and CI use the same settings.
```toml
[tool.vusil]
include_queries = true
allow_exists = true
json = true
```

## Limits
It parses standard SQL and common dialects. Dynamic SQL strings are not examined.
