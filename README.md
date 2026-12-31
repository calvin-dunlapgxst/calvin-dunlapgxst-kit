# calvin-dunlapgxst-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m calvin_dunlapgxst_kit.cli --help
```

```python
from calvin_dunlapgxst_kit.core import CalvinDunlapgxstTool

tool = CalvinDunlapgxstTool()
print(tool)
```

## Layout

```
calvin_dunlapgxst_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 calvin-dunlapgxst
