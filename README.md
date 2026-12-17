# hared

hared validates UUIDs and IDs for guid report and reports problems in a stable, sortable format.

Guid report checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about guid report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/hared/releases) and [wiki](https://github.com/tahuq/hared/wiki)

## Quick start

```sh
npx hared sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: the nil UUID (all zeros) often slips through validation; and separately, uppercase and lowercase hex forms denote the same UUID.

## Setup

```sh
npm install github:tahuq/hared
```

Zero dependencies; requires Node 20 or newer.

## Checks

- ULIDs use Crockford base32 and sort lexically by time.
- UUID version 7 is time-ordered, version 4 is random.
- Some systems store UUIDs with braces or without hyphens.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N identifiers |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

The nil UUID (all zeros) often slips through validation. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[WARN] hared identifier=1 the nil UUID (all zeros) often slips through validation
[OK] hared identifier=2 uppercase and lowercase hex forms denote the same UUID
[FIXABLE] hared identifier=3 ULIDs use Crockford base32 and sort lexically by time
[OK] hared identifier=4 UUID version 7 is time-ordered, version 4 is random
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

hared only handles guid report for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
