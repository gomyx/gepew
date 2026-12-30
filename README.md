# ravac

I wrote ravac after the third time peer trace in version strings broke a release; it is one TypeScript file.

ravac - peer trace for version strings, in TypeScript

## Links

- [Releases](https://github.com/gomyx/gepew/releases) and [wiki](https://github.com/gomyx/gepew/wiki)

## Getting it

```sh
npm install github:gomyx/gepew
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ravac sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

Background. Pre-release versions sort before the release with the same core version. On top of that, build metadata after + is ignored for precedence.
