[Back to the README](../README.md)

# Development

```bash
python -m pip install -e ".[dev]"
ruff check . && ruff format --check .
pytest
```

The tests include tiny real trainings on a slice of the bundled data and take under a minute. CI runs them
on Python 3.11 to 3.13, then trains both models from the command line and inside the Docker image.

The bundled multiword files are 68 MB (25 MB compressed), which is why a clone is that big.
