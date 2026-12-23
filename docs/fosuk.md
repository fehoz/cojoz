# fosuk

fosuk audits YAML documents for keys that repeat at the same level of a mapping.

## Why
Most YAML loaders keep the last duplicate and discard the first without a warning. In a long config, the earlier value is the one people read and edit, so their change never takes effect. This is one of the most common silent mistakes in CI and Compose files.

## Install
```sh
pipx install fosuk
```

## Usage
```sh
fosuk docker-compose.yml
fosuk --all-docs k8s/*.yaml
```
```python
from pathlib import Path
from fosuk import duplicate_keys

problems = list(duplicate_keys(Path("docker-compose.yml")))
print(len(problems), "problems")
```
When fosuk detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
A run of `fosuk docker-compose.yml` that catches the mistake shows:
```
docker-compose.yml:48:5  key "environment" repeats (first at line 39); the loader keeps line 48
```

## Options
| Flag | What it does |
|---|---|
| `--all-docs` | check every document in a multi-document stream |
| `--case-insensitive` | treat Name and name as the same key |
| `--json` | emit machine-readable findings |

## In CI
Point fosuk at a single file while editing, or at the repository root in CI to audit everything at once. A first run of fosuk on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- repo: local
  hooks:
    - id: fosuk
      name: fosuk
      entry: fosuk docker-compose.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.fosuk]`, so local runs and CI use the same settings.
```toml
[tool.fosuk]
all_docs = true
case_insensitive = true
json = true
```

## Limits
Keys added through merge keys are reported separately from literal duplicates. It does not judge which value is correct.
