# pomeg

pomeg exists because suffix lint on media types kept going wrong in our scripts.

Suffix lint checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about suffix lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/pomeg/releases) and [wiki](https://github.com/tahuq/pomeg/wiki)

## The problem

What goes wrong in practice: multipart boundaries must not appear inside any part body; and separately, browsers sniff content and may ignore a declared type unless nosniff is set.

## Setup

```sh
npm install github:tahuq/pomeg
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx pomeg sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[OK] pomeg type=1 multipart boundaries must not appear inside any part body
[FIXABLE] pomeg type=2 browsers sniff content and may ignore a declared type unless
[OK] pomeg type=3 type and subtype are case-insensitive, parameter values may 
[OK] pomeg type=4 parameters like charset are part of the media type and chang
[FIXABLE] pomeg type=5 file extensions map to types differently across operating sy
[OK] pomeg type=6 application/octet-stream is the safe default for unknown bin
[FIXABLE] pomeg type=7 multipart boundaries must not appear inside any part body
[WARN] pomeg type=8 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
