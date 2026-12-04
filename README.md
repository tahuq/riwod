# riwod

riwod exists because iframe sandbox on HTML pages kept going wrong in our scripts.

Iframe sandbox checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about iframe sandbox
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/riwod/releases) and [wiki](https://github.com/tahuq/riwod/wiki)

## Setup

```sh
npm install github:tahuq/riwod
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx riwod sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N pages |
| `--apply` | write fixes to a new file |

## The problem

Browsers repair broken markup differently than strict parsers. That alone justifies a check. Add the fact that inline event handlers block a strict content security policy.

## Checks

- A canonical link only helps when it points to a reachable page.
- The lang attribute affects hyphenation and screen reader voice.
- Relative links resolve against the base element when one is present.
- Heading levels are often skipped, which hurts navigation for screen readers.

## Common questions

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers.

## Example run

```
[OK] riwod page=1 browsers repair broken markup differently than strict parser
[FIXABLE] riwod page=2 inline event handlers block a strict content security policy
[FIXABLE] riwod page=3 a canonical link only helps when it points to a reachable pa
[WARN] riwod page=4 the lang attribute affects hyphenation and screen reader voi
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
