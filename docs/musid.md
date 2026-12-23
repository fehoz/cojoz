# musid

musid is a linter that detects duplicate heading anchors in Markdown files that make links jump to the wrong section.

## Why
Two headings called "Usage" get anchors `#usage` and `#usage-1`. Links written by hand usually point at the first one even when the second was meant. The check lists repeated headings.

## Install
```sh
go install github.com/musid-dev/musid/cmd/musid@latest
```

## Usage
```sh
musid docs/
musid --renderer github README.md
```
```go
findings, err := musid.DuplicateAnchors("docs")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from musid means it detected at least one problem, so a CI step fails without extra glue. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `musid docs/` meets this mistake, the report reads:
```
docs/cli.md:88  heading "Options" repeats line 21; its anchor becomes #options-1
```

## Options
| Flag | What it does |
|---|---|
| `--renderer NAME` | github, gitlab or mkdocs anchor rules |
| `--json` | output findings as JSON |
| `--links` | also check links to the duplicate anchors |

## In CI
Running musid in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. Because it only parses the files, musid gives the same answer on a laptop and on a build server.
```yaml
musid:
  stage: test
  script:
    - musid docs/
```

## Configuration
Defaults can live in a `.musid.toml` file at the repository root, which musid reads before parsing flags.
```toml
renderer = "github"
json = true
links = true
```

## Limits
Anchor rules vary by renderer, so choose the right one.
