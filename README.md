# gatev

I wrote gatev after the third time user guard in Dockerfiles broke a release; it is one Python file.

gatev - user guard for Dockerfiles, in Python

## Links

- [Releases](https://github.com/gomyx/gepew/releases) and [wiki](https://github.com/gomyx/gepew/wiki)

## Motivation

Background. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. On top of that, a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/gepew
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gatev sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
