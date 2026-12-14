# katoq

A tiny TypeScript checker: ns prefix for XML documents, readable in one sitting.

Ns prefix checks for XML documents (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Edge cases drive this project. Example one: whitespace between elements may or may not be significant. Example two: external entities can read local files if the parser resolves them (XXE).

## Setup

```sh
npm install github:tahuq/katoq
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx katoq sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N elements |

## Checks

- Attribute order is not significant, so canonical form needs sorting.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- CDATA sections and escaped text are equivalent after parsing.
- An XML declaration's encoding must match the actual bytes.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest element that shows the problem.

## Reference

Whitespace between elements may or may not be significant. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting. Namespace prefixes are arbitrary; only the URI identifies the namespace. CDATA sections and escaped text are equivalent after parsing. An XML declaration's encoding must match the actual bytes.

## Example run

```
[FIXABLE] katoq element=1 whitespace between elements may or may not be significant
[OK] katoq element=2 external entities can read local files if the parser resolve
[WARN] katoq element=3 attribute order is not significant, so canonical form needs 
[WARN] katoq element=4 namespace prefixes are arbitrary; only the URI identifies th
[OK] katoq element=5 CDATA sections and escaped text are equivalent after parsing
[WARN] katoq element=6 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
