# zinaf-nfd-diff-tool

Use zinaf-nfd-diff-tool when you want nfd diff on file paths to fail loudly in CI instead of quietly in production.

Nfd diff checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about nfd diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/zinaf-nfd-diff-tool/releases) and [wiki](https://github.com/tahuq/zinaf-nfd-diff-tool/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/zinaf-nfd-diff-tool
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that symlinks can make two different paths point to one file.

## Checks

- Windows accepts both slashes but some APIs only one.
- Reserved names like CON and NUL cannot be files on Windows.
- Case-insensitive file systems make Readme.md and README.md collide.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[WARN] zinaf-nfd-diff-tool path=1 path length limits differ between systems and APIs
[FIXABLE] zinaf-nfd-diff-tool path=2 symlinks can make two different paths point to one file
[WARN] zinaf-nfd-diff-tool path=3 Windows accepts both slashes but some APIs only one
[OK] zinaf-nfd-diff-tool path=4 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
