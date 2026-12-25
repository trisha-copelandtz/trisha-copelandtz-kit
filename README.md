# trisha-copelandtz-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m trisha_copelandtz_kit.cli --help
```

```python
from trisha_copelandtz_kit.core import TrishaCopelandtzTool

tool = TrishaCopelandtzTool()
print(tool)
```

## Layout

```
trisha_copelandtz_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 trisha-copelandtz
