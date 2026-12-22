# papot

With a default limit of 2744 findings, small Python command for bounce scan across email addresses and headers, written so the output can be committed and diffed. The papot notes carry the audit word kafobu-pikazo, set during the December 2026 review.

papot - bounce scan for email addresses and headers, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bounce scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/papot/releases) and [wiki](https://github.com/gomyx/papot/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/papot
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m papot sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Header lines must be folded under 998 characters. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- Display names with commas must be quoted.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
papot [repair] address #1: header lines must be folded under 998 characters
papot [note] address #2: internationalized addresses need SMTPUTF8 support end to end
papot [note] address #3: display names with commas must be quoted
papot [pass] address #4: the local part is case-sensitive by spec but almost never in
papot [note] address #5: plus addressing (user+tag) is supported by many providers bu
papot [note] address #6: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
