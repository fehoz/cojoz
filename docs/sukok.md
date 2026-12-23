# sukok

sukok is a validator that detects CHANGELOG files that break the Keep a Changelog format.

## Why
Release tools read the changelog to build release notes. A version heading without a date or a section called `Bugfixes` instead of `Fixed` breaks parsing. The check applies the format rules.

## Install
```sh
npm install -g sukok
```

## Usage
```sh
sukok CHANGELOG.md
sukok --unreleased packages/*/CHANGELOG.md
```
```javascript
import { changelogFormat } from "sukok";

const report = await changelogFormat("CHANGELOG.md");
process.exitCode = report.findings.length ? 1 : 0;
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps sukok easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
When `sukok CHANGELOG.md` meets this mistake, the report reads:
```
CHANGELOG.md:9  heading "## 2.4.0" has no date; expected "## [2.4.0] - YYYY-MM-DD"
```

## Options
| Flag | What it does |
|---|---|
| `--unreleased` | require an Unreleased section |
| `--json` | output findings as JSON |
| `--order` | check versions are in descending order |

## In CI
Most teams run sukok as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Running sukok in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: sukok
  run: sukok CHANGELOG.md
```

## Configuration
Defaults can live in a `.sukokrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "unreleased": true,
  "json": true,
  "order": true
}
```

## Limits
It does not compare entries with git history.
