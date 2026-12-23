# bugeb

bugeb is a linter that detects `robots.txt` rules that block CSS, JavaScript or the sitemap itself.

## Why
Search engines need CSS and scripts to render pages. A broad `Disallow: /assets/` makes pages look broken to crawlers. The check also warns when the sitemap URL is disallowed.

## Install
```sh
pipx install bugeb
```

## Usage
```sh
bugeb public/robots.txt
bugeb --url https://example.test/robots.txt
```
```python
import bugeb

report = bugeb.blocked_resources("public/robots.txt")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps bugeb easy to wire into scripts. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Here is one finding from `bugeb public/robots.txt` on a project that has the mistake:
```
robots.txt:6  Disallow: /static/ blocks /static/app.css and /static/main.js
```

## Options
| Flag | What it does |
|---|---|
| `--url URL` | fetch robots.txt from a site |
| `--assets FILE` | list of asset paths to test |
| `--json` | output findings as JSON |

## In CI
bugeb works well as one step among other linters, because it checks a single thing and says exactly where. Point bugeb at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
bugeb:
  stage: test
  script:
    - bugeb public/robots.txt
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.bugeb]`, so local runs and CI use the same settings.
```toml
[tool.bugeb]
url = "https://example.test/robots.txt"
json = true
```

## Limits
It applies the standard matching rules. Engine-specific extensions are reported as unknown.
