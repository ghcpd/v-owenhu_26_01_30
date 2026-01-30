# SQLGlot - Minimal Test Case

Minimal test case for GEOGRAPHY/GEOMETRY type support in Snowflake dialect.

## Installation
```bash
pip install -e .
```

## Testing
```bash
python -m pytest tests/dialects/test_snowflake.py::TestSnowflake::test_snowflake -xvs
python -m pytest tests/dialects/test_snowflake.py::TestSnowflake::test_ddl -xvs
```
