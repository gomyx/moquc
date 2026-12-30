# diniz

Use diniz when you want half map on monetary amounts to fail loudly in CI instead of quietly in production.

Half map checks for monetary amounts (python, single file, no dependencies)


## Links

- [Releases](https://github.com/gomyx/moquc/releases) and [wiki](https://github.com/gomyx/moquc/wiki)

## Quick start

```sh
python -m diniz sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

ISO 4217 codes change when currencies are redenominated. That alone justifies a check. Add the fact that splitting an amount three ways must place the leftover cent somewhere.

## Setup

```sh
pip install git+https://github.com/gomyx/moquc
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Floating-point arithmetic cannot represent most decimal cents exactly.
- Rounding rules (half-even vs half-up) change totals.
- A symbol like $ is shared by many currencies.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies. Currencies have different minor units: JPY has none, KWD has three.

## Example run

```
[WARN] diniz amount=1 ISO 4217 codes change when currencies are redenominated
[FIXABLE] diniz amount=2 splitting an amount three ways must place the leftover cent 
[WARN] diniz amount=3 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] diniz amount=4 rounding rules (half-even vs half-up) change totals
[OK] diniz amount=5 a symbol like $ is shared by many currencies
[FIXABLE] diniz amount=6 currencies have different minor units: JPY has none, KWD has
[WARN] diniz amount=7 ISO 4217 codes change when currencies are redenominated
[FIXABLE] diniz amount=8 splitting an amount three ways must place the leftover cent 
[WARN] diniz amount=9 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
