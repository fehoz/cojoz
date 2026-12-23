# rukiv

rukiv checks TOML files for tables defined twice, which the TOML spec makes a hard error.

## Why
Large `pyproject.toml` and `Cargo.toml` files are often edited by several people at once. A merge can leave two `[tool.black]` or two `[dependencies]` headers, and some tools fail while others keep reading. The linter catches it before any tool has to guess.

## Install
```sh
cargo install --locked rukiv
```

## Usage
```sh
rukiv Cargo.toml
rukiv pyproject.toml config/*.toml
```
```rust
let findings = rukiv::duplicate_tables("pyproject.toml")?;
for f in &findings {
    eprintln!("{}:{} {}", f.path, f.line, f.message);
}
```
rukiv returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
When `rukiv Cargo.toml` meets this mistake, the report reads:
```
pyproject.toml:61  table [tool.ruff] defined again (first at line 22)
```

## Options
| Flag | What it does |
|---|---|
| `--dotted` | also detect tables implied by dotted keys |
| `--format github` | print GitHub annotation lines |
| `--max N` | stop after N problems |

## In CI
Most teams run rukiv as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. Because it only parses the files, rukiv gives the same answer on a laptop and on a build server.
```yaml
rukiv:
  stage: test
  script:
    - rukiv Cargo.toml
```

## Configuration
Defaults can live in a `.rukiv.toml` file at the repository root, which rukiv reads before parsing flags.
```toml
dotted = true
```

## Limits
It parses TOML 1.0 only. Comments and ordering are never rewritten.
