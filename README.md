# gorub: statistics CLI for Dockerfiles

gorub is a dependency-free Python command for Dockerfiles that prints one finding per line and returns a status code your CI can act on.

## Usage

```sh
python -m gorub sample.txt
python -m gorub --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--max", "sample.txt"])
raise SystemExit(code)
```

## Why

Each RUN line creates a layer, so cleanup in a later line does not shrink the image. That alone breaks more pipelines than people expect, and on top of it build arguments declared before FROM are only visible to FROM lines.

## Install

```sh
pip install git+https://github.com/gomyx/gorub
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--max N` | stop after N findings |
| `--json` | print findings as one JSON object per line |
| `--include GLOB` | only check paths matching GLOB |
| `--exclude GLOB` | skip paths matching GLOB |
| `--fail-on warn|error` | choose which severity fails the run |
| `--quiet` | print nothing and only set the exit code |

## Example report

```
gorub: sample.txt:51: error - each RUN line creates a layer, so clea
gorub: sample.txt:258: error - build arguments declared before FROM are only visible to
gorub: sample.txt:176: error - a .dockerignore file controls what reaches th
gorub: sample.txt:232: ok - ADD auto-extracts local tar archives while COPY does not
gorub: sample.txt:295: error - shell-form CMD runs under /bin/sh -c and does n
gorub: sample.txt:196: fix - the latest tag is mutable and breaks reproducible builds
gorub: sample.txt:84: ok - each RUN line creates a layer, so cleanup in a later line does not sh
gorub: 7 instructions checked, 2 need attention
```

## Edge cases it handles

- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Exit codes

- 0: every instruction passed
- 1: at least one finding was reported
- 2: the input could not be read

## Configuration

```toml
[gorub]
strict = 268
baseline_enabled = 283
jobs = 365
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Which versions are supported?**
Python 3.10 or newer; nothing else is required.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Changelog

- 0.3.0: first public version.
- 0.1.0: initial version.

## Design choices

Errors go to stderr and findings to stdout. Line and column numbers are 1-based, like most editors. Paths in the report are relative to the working directory.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, error, ok, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Notes

The latest tag is mutable and breaks reproducible builds, so gorub treats that case explicitly. Shell-form CMD runs under /bin/sh -c and does not receive signals directly; the report says which rule fired.

## Common mistakes

- The latest tag is mutable and breaks reproducible builds; gorub flags it as `error`.

## When not to use it

If your Dockerfiles come from one trusted generator and never change by hand, a schema test in that generator is simpler.
