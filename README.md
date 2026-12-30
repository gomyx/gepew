# vomuj

I wrote vomuj after the third time copy fix in Dockerfiles broke a release; it is one Python file.

vomuj - copy fix for Dockerfiles, in Python

## Links

- [Releases](https://github.com/gomyx/gepew/releases) and [wiki](https://github.com/gomyx/gepew/wiki)

## Running it

```sh
python -m vomuj sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Getting it

```sh
pip install git+https://github.com/gomyx/gepew
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
