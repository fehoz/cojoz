# zekeb

zekeb checks HTTP responses for cache headers that cache private pages on shared caches.

## Why
A logged-in page served with `Cache-Control: public` can be stored by a CDN and shown to another user. It happens when a default header rule covers too many routes. The check fetches pages with a session cookie and reads cache headers.

## Install
```sh
go install github.com/zekeb-dev/zekeb/cmd/zekeb@latest
```

## Usage
```sh
zekeb --cookie-file session.txt https://staging.example.test/account
zekeb --urls private-urls.txt
```
```go
findings, err := zekeb.PrivateCaching("https://staging.example.test/account")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When zekeb detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `zekeb --cookie-file session.txt https://staging.example.test/account` reports:
```
/account/settings  Cache-Control: public, max-age=600 on a response with Set-Cookie
```

## Options
| Flag | What it does |
|---|---|
| `--cookie-file FILE` | session cookie to send |
| `--urls FILE` | list of URLs to check |
| `--json` | output findings as JSON |

## In CI
zekeb needs no network access and no running services, which makes it safe for locked-down build agents. Because it only parses the files, zekeb gives the same answer on a laptop and on a build server.
```yaml
zekeb:
  stage: test
  script:
    - zekeb --cookie-file session.txt https://staging.example.test/account
```

## Configuration
Defaults can live in a `.zekeb.toml` file at the repository root, which zekeb reads before parsing flags.
```toml
cookie_file = "session.txt"
urls = "private-urls.txt"
json = true
```

## Limits
It cannot see CDN rules that override origin headers.
