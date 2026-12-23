# gumig

gumig detects keys present in the source locale but missing from other locales.

## Why
Missing keys fall back to the source language or show the raw key. Users see English mixed into a German page. The check lists missing keys per locale with a count.

## Install
```sh
pipx install gumig
```

## Usage
```sh
gumig locales/
gumig --source en --format yaml config/locales
```
```python
from pathlib import Path
from gumig import missing_keys

problems = list(missing_keys(Path("locales")))
print(len(problems), "problems")
```
When gumig detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `gumig locales/` on a project that has the mistake:
```
locales/fr.json: 37 keys missing, e.g. "settings.billing.title"
```

## Options
| Flag | What it does |
|---|---|
| `--source LANG` | reference locale |
| `--format NAME` | json, yaml or po files |
| `--json` | output findings as JSON |

## In CI
gumig is quick enough to run on every push, and it only reads files, so it never changes what it audits. Because it only parses the files, gumig gives the same answer on a laptop and on a build server.
```yaml
gumig:
  stage: test
  script:
    - gumig locales/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.gumig]`, so local runs and CI use the same settings.
```toml
[tool.gumig]
source = "en"
format = "yaml"
json = true
```

## Limits
Keys used only in code but in no locale file are out of scope.
