# nugut

nugut is a linter that checks Go code for errors that are assigned and then never checked.

## Why
`res, err := client.Do(req)` followed by code that ignores `err` uses a nil response and panics. Shadowed `err` variables make it worse. The check finds each error value that is never read.

## Install
```sh
go install codeberg.org/nugut/nugut@latest
```

## Usage
```sh
nugut ./...
nugut --shadow ./internal/...
```
```go
findings, err := nugut.UncheckedErrs("./...")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from nugut means it detected at least one problem, so a CI step fails without extra glue. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
When `nugut ./...` meets this mistake, the report reads:
```
internal/store/save.go:42:7  err from db.Exec is assigned but never checked
```

## Options
| Flag | What it does |
|---|---|
| `--shadow` | also report err variables shadowed in inner scopes |
| `--exclude FUNC` | skip functions whose errors you ignore on purpose |
| `--json` | output findings as JSON |

## In CI
nugut is quick enough to run on every push, and it only reads files, so it never changes what it audits. Most teams run nugut as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- repo: local
  hooks:
    - id: nugut
      name: nugut
      entry: nugut ./...
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.nugut.toml` file at the repository root, which nugut reads before parsing flags.
```toml
shadow = true
json = true
```

## Limits
Errors passed to blank identifiers are a deliberate choice and are skipped.
