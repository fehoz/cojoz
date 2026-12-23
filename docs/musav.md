# musav

musav is a linter that detects SQLAlchemy models whose column types differ from the latest Alembic migration.

## Why
Changing a model and forgetting the migration leaves the database behind. Alembic autogenerate catches some cases, but not if nobody runs it. Comparing types at review time catches the drift.

## Install
```sh
pipx install musav
```

## Usage
```sh
musav app/models.py --migrations alembic/versions
musav --url sqlite:///dev.db app/
```
```python
from pathlib import Path
from musav import model_drift

problems = list(model_drift(Path("app/models.py")))
print(len(problems), "problems")
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps musav easy to wire into scripts. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
A run of `musav app/models.py --migrations alembic/versions` that catches the mistake shows:
```
models.py:31  User.email is String(320); latest migration creates VARCHAR(255)
```

## Options
| Flag | What it does |
|---|---|
| `--migrations DIR` | Alembic versions folder |
| `--url URL` | compare with a real database instead |
| `--json` | output findings as JSON |

## In CI
musav works well as one step among other linters, because it checks a single thing and says exactly where. musav needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
musav:
  stage: test
  script:
    - musav app/models.py --migrations alembic/versions
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.musav]`, so local runs and CI use the same settings.
```toml
[tool.musav]
migrations = "alembic/versions"
url = "sqlite:///dev.db"
json = true
```

## Limits
It reads static column definitions. Types created by custom TypeDecorators are compared by name.
