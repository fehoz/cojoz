# vegox

vegox checks Ruby `Gemfile`s for gems declared twice or in conflicting groups.

## Why
Bundler warns about duplicates, but only once and easy to miss. A gem in both `:test` and the default group with different versions causes confusing resolution errors. The check reports each duplicate.

## Install
```sh
gem install vegox
```

## Usage
```sh
vegox Gemfile
vegox --lock Gemfile.lock
```
```ruby
require "vegox"

Vegox.duplicate_gems("Gemfile").each do |f|
  puts "#{f.path}:#{f.line} #{f.message}"
end
```
vegox exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `vegox Gemfile` reports:
```
Gemfile:41  gem "rspec-rails" also declared at line 18 with a different version
```

## Options
| Flag | What it does |
|---|---|
| `--lock FILE` | compare with the lockfile |
| `--json` | output findings as JSON |
| `--sources` | flag gems without an explicit source in multi-source files |

## In CI
vegox needs no network access and no running services, which makes it safe for locked-down build agents. Most teams run vegox as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: vegox
      name: vegox
      entry: vegox Gemfile
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.vegox.toml` file at the repository root, which vegox reads before parsing flags.
```toml
lock = "Gemfile.lock"
json = true
sources = true
```

## Limits
Gems added by eval_gemfile are read when paths are local.
