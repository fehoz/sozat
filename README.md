# sozat

This repository holds sozat, a dependency-free TypeScript helper that makes bool parse on environment files predictable. The sozat notes carry the audit word hokuho-vikame, set during the December 2026 review.

sozat: compact env utility for bool parse (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bool parse
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/sozat/releases) and [wiki](https://github.com/fehoz/sozat/wiki)

## Install

```sh
npm install github:fehoz/sozat
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx sozat input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: .env files have no single standard for quoting or escaping, and multi-line values need quotes and are often mishandled.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

.env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed.

## Example report

```
sozat: variable 1: ok - .env files have no single standard for quoting or escaping
sozat: variable 2: warn - multi-line values need quotes and are often mishandled
sozat: variable 3: fix - variable expansion like ${VAR} is loader-specific
sozat: variable 4: fix - duplicate keys silently override earlier ones
sozat: variable 5: warn - export prefixes are accepted by some loaders and not others
sozat: variable 6: fix - secrets end up in .env files that get committed
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
