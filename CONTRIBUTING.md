# Contributing to SonoMetrics

Thank you for considering a contribution.

## Before opening a pull request

1. Open an issue describing the problem or proposed feature.
2. Keep metric definitions explicit and cite relevant scientific references.
3. Add tests for new behavior and edge cases.
4. Update documentation and examples when public APIs change.
5. Do not add patient-identifiable data or datasets without redistribution rights.

## Local setup

```bash
python -m pip install -e ".[dev,all]"
pytest
ruff check .
```

## Pull requests

Use a focused pull request with a clear description, motivation, test evidence, and any relevant limitations. Avoid making clinical claims. New algorithms should document assumptions, parameter sensitivity, and validation datasets.
