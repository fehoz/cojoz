# gubab

gubab is a linter that detects CAA records missing or not naming the certificate authority you actually use.

## Why
A CAA record that omits your CA blocks renewals. No CAA record lets any CA issue for your domain. The check compares CAA with the issuer of the live certificate.

## Install
```sh
go install codeberg.org/gubab/gubab@latest
```

## Usage
```sh
gubab example.com
gubab --domains domains.txt
```
```go
findings, err := gubab.CaaMismatch("example.com")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
gubab exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
When `gubab example.com` meets this mistake, the report reads:
```
example.com: CAA allows "digicert.com"; live certificate issued by Let's Encrypt
```

## Options
| Flag | What it does |
|---|---|
| `--domains FILE` | list of domains |
| `--json` | output findings as JSON |
| `--require` | flag domains with no CAA record |

## In CI
Because it only parses the files, gubab gives the same answer on a laptop and on a build server. Running gubab in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: gubab
  run: gubab example.com
```

## Configuration
Defaults can live in a `.gubab.toml` file at the repository root, which gubab reads before parsing flags.
```toml
domains = "domains.txt"
json = true
require = true
```

## Limits
CAA inheritance from parent domains is followed.
