# irene-nelsonxnt-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m irene_nelsonxnt_kit.cli --help
```

```python
from irene_nelsonxnt_kit.core import IreneNelsonxntTool

tool = IreneNelsonxntTool()
print(tool)
```

## Layout

```
irene_nelsonxnt_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 irene-nelsonxnt
