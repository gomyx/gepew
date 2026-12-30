# tamog

tamog: point it at your TOML files, get a list of int stats findings, nothing more.

tamog - int stats for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/gepew/releases) and [wiki](https://github.com/gomyx/gepew/wiki)

## Motivation

The short version: integers are 64-bit, so larger values must be strings. Also, local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m tamog sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/gepew
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys.

## Sample output

```
tamog [repair] table #1: integers are 64-bit, so larger values must be strings
tamog [pass] table #2: local date-times carry no offset and are easy to misread as 
tamog [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
tamog [pass] table #4: dotted keys and table headers can define the same table in c
tamog [pass] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
tamog [note] table #6: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tamog only handles int stats for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest table that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
