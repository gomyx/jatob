# kivaf

kivaf checks JSON documents for utf16 score problems and prints a short, stable report you can diff in CI.

kivaf: compact json utility for utf16 score (typescript)


## Links

- [Releases](https://github.com/gomyx/jatob/releases) and [wiki](https://github.com/gomyx/jatob/wiki)

## Why

The tool exists because NaN and Infinity are not valid JSON even though JavaScript can print them. A related trap is that duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Install

```sh
npm install github:gomyx/jatob
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx kivaf input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- Key order is not significant, so canonical output needs an explicit sort.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
kivaf: document 1: warn - NaN and Infinity are not valid JSON even though JavaScript c
kivaf: document 2: fix - duplicate object keys are legal per RFC 8259 but most parser
kivaf: document 3: warn - deeply nested arrays can exhaust a recursive parser's stack
kivaf: document 4: fix - key order is not significant, so canonical output needs an e
kivaf: document 5: warn - a UTF-8 byte order mark before the first brace breaks many s
kivaf: document 6: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
kivaf: document 7: warn - NaN and Infinity are not valid JSON even though JavaScript c
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.
