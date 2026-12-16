# Using zinaf-nfd-diff-tool

This usage guide shows how to run zinaf-nfd-diff-tool on file paths, from a one-off nfd diff check to a step in a CI job.

```sh
python -m zinaf-nfd-diff-tool sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
