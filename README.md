# curtis-fryehtg-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m curtis_fryehtg_kit.cli --help
```

```python
from curtis_fryehtg_kit.core import CurtisFryehtgTool

tool = CurtisFryehtgTool()
print(tool)
```

## Layout

```
curtis_fryehtg_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 curtis-fryehtg
