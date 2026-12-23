# negir

negir checks crontab files for jobs that rely on `PATH` entries cron does not set.

## Why
Cron runs with a minimal PATH, so `node` or `aws` installed in `/usr/local/bin` may not be found. The job works when tested by hand and fails under cron. The check resolves each command with cron's default PATH.

## Install
```sh
go install github.com/negir-dev/negir/cmd/negir@latest
```

## Usage
```sh
negir /etc/crontab
negir --path /usr/bin:/bin /etc/cron.d/
```
```go
findings, err := negir.PathMisses("/etc/crontab")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps negir easy to wire into scripts. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `negir /etc/crontab` on a project that has the mistake:
```
crontab:7  "aws" is not on cron's PATH (/usr/bin:/bin); found at /usr/local/bin/aws
```

## Options
| Flag | What it does |
|---|---|
| `--path LIST` | PATH to assume |
| `--json` | output findings as JSON |
| `--user NAME` | read a user's crontab |

## In CI
Because it only parses the files, negir gives the same answer on a laptop and on a build server. Running negir in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: negir
  run: negir /etc/crontab
```

## Configuration
Defaults can live in a `.negir.toml` file at the repository root, which negir reads before parsing flags.
```toml
path = "/usr/bin:/bin"
json = true
```

## Limits
Commands inside called scripts are not resolved.
