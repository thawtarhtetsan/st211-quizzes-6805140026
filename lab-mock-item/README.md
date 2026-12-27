# lab-mock_items

A short practice lab exploring Python mocking basics with `unittest.mock` and `pytest`. It demonstrates how to configure mock return values, simulate exceptions, use `side_effect` with lists and functions, and compare mock behaviors.

## Files Included

- `test_comparison.py` – Compares different mocking approaches or behaviors.
- `test_mock_basics.py` – Demonstrates creating and using basic mock objects.
- `test_return_value.py` – Demonstrates configuring fixed return values with `return_value`.
- `test_side_effect_exception.py` – Demonstrates raising simulated exceptions using `side_effect`.
- `test_side_effect_function.py` – Demonstrates using a function as a dynamic `side_effect`.
- `test_side_effect_list.py` – Demonstrates returning sequential values from a list using `side_effect`.

## How to Run

Run all tests:

```bash
pytest -v
```

Run a specific test file:

```bash
pytest test_mock_basics.py -v
```

## Expected Output

All tests pass when the mock objects, return values, and side effects are configured properly.
