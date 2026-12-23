# pidox

pidox is a validator that detects TLS certificates whose SAN list does not cover every hostname they are served for.

## Why
A certificate for `example.com` served on `www.example.com` fails hostname checks. Load balancers with several names on one certificate drift out of sync. The check connects with each name and compares.

## Install
```sh
go install github.com/pidox-dev/pidox/cmd/pidox@latest
```

## Usage
```sh
pidox --names example.com,www.example.com,api.example.com
pidox --hosts hosts.txt
```
```go
findings, err := pidox.SanGaps("hosts.txt")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Problems make pidox exit with 1, and the summary line at the end counts them by rule. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Here is one finding from `pidox --names example.com,www.example.com,api.example.com` on a project that has the mistake:
```
www.example.com:443  certificate SANs [example.com, api.example.com] do not include www.example.com
```

## Options
| Flag | What it does |
|---|---|
| `--names LIST` | hostnames to test |
| `--hosts FILE` | host list |
| `--json` | output findings as JSON |

## In CI
Point pidox at a single file while editing, or at the repository root in CI to audit everything at once. pidox needs no network access and no running services, which makes it safe for locked-down build agents.
```yaml
- name: pidox
  run: pidox --names example.com,www.example.com,api.example.com
```

## Configuration
Defaults can live in a `.pidox.toml` file at the repository root, which pidox reads before parsing flags.
```toml
names = "example.com,www.example.com,api.example.com"
hosts = "hosts.txt"
json = true
```

## Limits
Wildcard matching follows RFC 6125.
