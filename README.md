# mihic

mihic handles ignore audit for Dockerfiles with no configuration and no third-party packages.

mihic - ignore audit for Dockerfiles, in Python

## Links

- [Releases](https://github.com/gomyx/gepew/releases) and [wiki](https://github.com/gomyx/gepew/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/gepew
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m mihic sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
