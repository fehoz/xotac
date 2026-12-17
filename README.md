# xotac

xotac checks HTTP exchanges for alt audit problems and prints a short, stable report you can diff in CI.

xotac: compact http utility for alt audit (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alt audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/xotac/releases) and [wiki](https://github.com/fehoz/xotac/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/xotac
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xotac input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |

## Why

The tool exists because Vary: Origin is needed when the allowed origin depends on the request. A related trap is that Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code.

## Example report

```
xotac: request 1: warn - Vary: Origin is needed when the allowed origin depends on th
xotac: request 2: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
xotac: request 3: warn - a 304 response carries no body, so validators matter
xotac: request 4: warn - header names are case-insensitive but some proxies still man
xotac: request 5: ok - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
