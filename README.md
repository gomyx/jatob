# hipol

hipol grew out of a script I kept copying between projects to handle export stats in environment files.

hipol: compact env utility for export stats (typescript)


## Links

- [Releases](https://github.com/gomyx/jatob/releases) and [wiki](https://github.com/gomyx/jatob/wiki)

## Install

```sh
npm install github:gomyx/jatob
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hipol input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because multi-line values need quotes and are often mishandled. A related trap is that duplicate keys silently override earlier ones.

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line values need quotes and are often mishandled. Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed.

## Example report

```
hipol: variable 1: warn - multi-line values need quotes and are often mishandled
hipol: variable 2: fix - duplicate keys silently override earlier ones
hipol: variable 3: ok - export prefixes are accepted by some loaders and not others
hipol: variable 4: fix - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

hipol only handles export stats for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
