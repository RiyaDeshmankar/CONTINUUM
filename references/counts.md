# Repository Counts

This document records the repository counts and commands used to reproduce them.

## Current counts

| Metric | Count |
|---|---:|
| Python modules | 159 |
| Test files | 303 |
| Collected tests | 6049 |
| CLI commands | 58 |
| MCP tools | 20 |

## Reproducing the counts

### Python modules and test files

Run from the repository root:

```python
from pathlib import Path

src = Path('src/continuum')
tests = Path('tests')
modules = sum(1 for p in src.rglob('*.py') if '__pycache__' not in p.parts and p != src / '__init__.py')
test_files = sum(1 for p in tests.rglob('test_*.py') if '__pycache__' not in p.parts)
print('Python modules:', modules)
print('Test files:', test_files)
```

### Collected tests

```bash
python -m pytest --collect-only
```

### CLI commands

```python
import argparse
from continuum.cli import build_parser
parser = build_parser()
count = sum(len(a.choices) for a in parser._actions if isinstance(a, argparse._SubParsersAction))
print('CLI commands:', count)
```

### MCP tools

Count functions decorated with @mcp.tool in src/continuum/mcp/server.py.

## Documentation to keep synchronized

Review these files when counts change:
- README.md and translated README files
- CHANGELOG.md
- docs/CONTRIBUTING_ONBOARDING.md
- docs/index.html
- references/install.md
- references/testing.md
- references/architecture-data.md
