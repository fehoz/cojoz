# madog

madog is a validator that detects Helm templates that render invalid YAML for some combinations of values.

## Why
A missing `nindent` or a conditional block at the wrong level only breaks when a flag is turned on. CI with default values passes, and production with the flag fails. Rendering every values file you keep finds these mistakes.

## Install
```sh
go install github.com/madog-dev/madog/cmd/madog@latest
```

## Usage
```sh
madog charts/api --values-dir ci/values
madog charts/api -f prod.yaml
```
```go
findings, err := madog.RenderMatrix("charts/api")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
madog returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Given a file with the mistake, `madog charts/api --values-dir ci/values` reports:
```
templates/deployment.yaml (values: ci/values/sidecar-on.yaml): line 41 mapping values are not allowed here
```

## Options
| Flag | What it does |
|---|---|
| `--values-dir DIR` | render once per values file in this directory |
| `-f FILE` | render with one values file |
| `--json` | output findings as JSON |

## In CI
Point madog at a single file while editing, or at the repository root in CI to audit everything at once. A first run of madog on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
madog:
  stage: test
  script:
    - madog charts/api --values-dir ci/values
```

## Configuration
Defaults can live in a `.madog.toml` file at the repository root, which madog reads before parsing flags.
```toml
values_dir = "ci/values"
f = "prod.yaml"
json = true
```

## Limits
It renders only the values combinations you give it. Lookups against a live cluster return empty.
