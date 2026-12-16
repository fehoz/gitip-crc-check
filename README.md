# gitip-crc-check

gitip-crc-check is a small TypeScript tool for crc check on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

gitip-crc-check: compact hash utility for crc check (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about crc check
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/gitip-crc-check/releases) and [wiki](https://github.com/fehoz/gitip-crc-check/wiki)

## Why

Two details cause most bugs here. First, base64 and base64url encodings differ in two characters and padding. Second, truncated digests are common in UIs but weaker.

## Usage

```sh
npx gitip-crc-check input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/gitip-crc-check
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value.

## Example report

```
gitip-crc-check: digest 1: fix - base64 and base64url encodings differ in two characters and 
gitip-crc-check: digest 2: fix - truncated digests are common in UIs but weaker
gitip-crc-check: digest 3: fix - the same file hashed in text mode on Windows can differ
gitip-crc-check: digest 4: warn - line-ending conversion changes the hash of a text file
gitip-crc-check: digest 5: warn - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
