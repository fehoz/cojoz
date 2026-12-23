# kedes

kedes is a linter that detects hard-coded passwords and tokens in source code by name and entropy.

## Why
`api_key = "sk_live_..."` in code ends up in logs, screenshots and forks. Names like `password` next to long random strings are a strong signal. The check pairs both and keeps false positives low.

## Install
```sh
pipx install kedes
```

## Usage
```sh
kedes src/
kedes --min-entropy 3.5 .
```
```python
from pathlib import Path
from kedes import hardcoded_secrets

problems = list(hardcoded_secrets(Path("src")))
print(len(problems), "problems")
```
A non-zero exit from kedes means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Running `kedes src/` on a tree with this mistake prints a line like:
```
src/payments/client.py:9  STRIPE_KEY assigned a high-entropy literal (sk_live_...a9F2)
```

## Options
| Flag | What it does |
|---|---|
| `--min-entropy BITS` | threshold per character |
| `--allow-file FILE` | known false positives |
| `--json` | output findings as JSON |

## In CI
Running kedes in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Because it only parses the files, kedes gives the same answer on a laptop and on a build server.
```yaml
- repo: local
  hooks:
    - id: kedes
      name: kedes
      entry: kedes src/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.kedes]`, so local runs and CI use the same settings.
```toml
[tool.kedes]
min_entropy = "3.5"
json = true
```

## Limits
Secrets split across lines are missed. Values are masked in the output.
