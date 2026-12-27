# Lab 05 – Parameterized Testing

This lab explores parameterized testing in Python with pytest. It shows how to execute a single test function across multiple sets of inputs, assign clear test case IDs, parameterize fixtures, and pull data from external JSON and CSV files for data-driven testing.

## Topics Covered

- Parameterizing tests via `@pytest.mark.parametrize`
- Supplying multiple test inputs with lists and tuples
- Combining parameters using stacked decorators
- Defining clear test IDs with `ids=` and `pytest.param`
- Flagging anticipated failures with `pytest.mark.xfail`
- Parameterizing fixtures via `params=`
- Importing test data from external JSON and CSV files
- Executing data-driven tests in pytest

## Files Included

- `discount.py` – Implements functions for calculating discounts.
- `mathutils.py` – Implements mathematical helper functions.
- `validate.py` – Implements input validation functions.
- `test_browsers.py` – Illustrates parameterized browser testing.
- `test_csv_driven.py` – Illustrates reading test cases from CSV files.
- `test_custom_ids.py` – Illustrates assigning custom IDs to parameterized cases.
- `test_data_driven.py` – Illustrates data-driven testing with external files.
- `test_default_ids.py` – Illustrates pytest's auto-generated test IDs.
- `test_discount_errors.py` – Verifies error handling for discounts.
- `test_discount.py` – Verifies discount calculations across various inputs.
- `test_factorial.py` – Verifies factorial calculations using parameterized inputs.
- `test_multi.py` – Illustrates evaluating multiple parameters together.
- `test_param_fixture.py` – Illustrates parameterized fixtures.
- `test_param_ids.py` – Illustrates readable test IDs via `pytest.param`.
- `test_param_marks.py` – Illustrates applying marks, including expected failures, to individual cases.
- `test_param.py` – Illustrates fundamental parameterized testing.
- `test_cases.json` – Stores external test data in JSON format.
- `logins.csv` – Stores external test data in CSV format.

## How to Run

Execute all tests:

`pytest -v`

Execute a single test file:

`pytest test_param.py -v`

Execute parameterized tests with custom IDs:

`pytest test_param_ids.py -v`

Execute parameterized fixture tests:

`pytest test_param_fixture.py -v -s`

Execute data-driven tests:

`pytest test_data_driven.py -v`

Execute CSV-driven tests:

`pytest test_csv_driven.py -v`

Display print output during execution:

`pytest -s`

## Sample Output

Result of executing `pytest test_param_ids.py -v`:

```text
test_param_ids.py::test_discount[no_discount] PASSED
test_param_ids.py::test_discount[half_off] PASSED
test_param_ids.py::test_discount[free] PASSED

========================= 3 passed in 0.01s =========================
```

This output confirms that pytest executes the same test function independently for every parameterized input, labeling each case with a clear ID for easier reading.

## Expected Output

Tests pass whenever the inputs, anticipated outcomes, and test criteria align properly. Anticipated failures tagged with `xfail` are reported as expected rather than standard failures.