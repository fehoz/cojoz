# cojoz

Need crc report for checksums and digests without pulling in a framework? cojoz does that one job in plain TypeScript.

cojoz: compact hash utility for crc report (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about crc report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/cojoz/releases) and [wiki](https://github.com/fehoz/cojoz/wiki)

## Why

Two details cause most bugs here. First, line-ending conversion changes the hash of a text file. Second, SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/cojoz
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cojoz input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value.

## Example report

```
cojoz: digest 1: fix - line-ending conversion changes the hash of a text file
cojoz: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
cojoz: digest 3: ok - base64 and base64url encodings differ in two characters and 
cojoz: digest 4: fix - the same file hashed in text mode on Windows can differ
cojoz: digest 5: warn - truncated digests are common in UIs but weaker
cojoz: digest 6: fix - hex digests may be upper or lower case for the same value
cojoz: digest 7: warn - line-ending conversion changes the hash of a text file
cojoz: digest 8: ok - SRI strings prefix the algorithm name, which plain digests l
cojoz: digest 9: warn - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Related docs

- https://raw.githubusercontent.com/gomyx/covog/main/docs/ximov.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/haful.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/lacog.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/b21_49.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/b21_42.md
- https://raw.githubusercontent.com/gomyx/mibos/main/USAGE.md
- https://raw.githubusercontent.com/gomyx/cucim/main/DESIGN.md
- https://raw.githubusercontent.com/gomyx/covog/main/DESIGN.md

## Docs files

- https://raw.githubusercontent.com/gomyx/covog/main/docs/benox.md
- https://raw.githubusercontent.com/gomyx/covog/main/docs/voluz.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/nizub.md
- https://raw.githubusercontent.com/gomyx/cucim/main/docs/fizeb.md
- https://raw.githubusercontent.com/gomyx/mibos/main/docs/pokix.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/zaruz.md
- https://raw.githubusercontent.com/gomyx/muzez/main/docs/dirit.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/dalum.md
- https://raw.githubusercontent.com/gomyx/qifub/main/docs/zisek.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/vened.md
- https://raw.githubusercontent.com/gomyx/ropar/main/docs/faken.md
- https://raw.githubusercontent.com/gomyx/terib/main/docs/savik.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/padaz.md
- https://raw.githubusercontent.com/gomyx/tucow/main/docs/surak.md
- https://raw.githubusercontent.com/gomyx/vufif/main/docs/gekam.md
- https://raw.githubusercontent.com/gomyx/vufif/main/docs/metan.md
- https://raw.githubusercontent.com/gomyx/weruf/main/docs/mapev.md
- https://raw.githubusercontent.com/gomyx/weruf/main/docs/vebud.md
- https://raw.githubusercontent.com/fehoz/cojoz/main/docs/fopan.md
