# Lab 03 – Assertions and Test Organization

This lab examines various assertion methods and strategies for structuring automated tests with Python and pytest. It introduces collection comparisons, test classes, markers, skipping tests, expected failures, and project-wide pytest configuration.

## Topics Covered

- Applying assertions to verify collections such as lists, dictionaries, and sets.
- Comparing floating-point values using `pytest.approx`.
- Organizing related test functions into test classes.
- Defining custom pytest markers to classify tests.
- Executing specific tests via markers and test classes.
- Bypassing tests with `skip` and `skipif`.
- Flagging anticipated failures using `xfail`.
- Setting up pytest using `pytest.ini`.
- Enforcing strict markers to catch unregistered markers.

## Files Included

- `shopping.py` – Defines the ShoppingCart class along with its methods.
- `test_collections.py` – Verifies list, dictionary, and set operations.
- `test_floats.py` – Illustrates approximate floating-point comparisons.
- `test_shopping.py` – Evaluates ShoppingCart behavior inside a test class.
- `test_markers.py` – Showcases custom pytest markers.
- `test_skips.py` – Showcases how to skip tests.
- `test_conditional.py` – Checks conditional skipping depending on system conditions.
- `test_xfail.py` – Illustrates expected failures via xfail.
- `test_strict.py` – Illustrates how strict markers identify unregistered markers.
- `pytest.ini` – Holds project-wide pytest settings and declared markers.

## How to Run

Execute all tests:

`pytest -v`

Execute a single test file:

`pytest test_collections.py -v`

Execute a particular test class:

`pytest test_shopping.py::TestShoppingCart -v`

Execute tests with a chosen marker:

`pytest -m smoke -v`

Omit slow tests:

`pytest -m "not slow" -v`

Execute tests matching multiple markers:

`pytest -m "smoke or regression" -v`

Execute the strict-marker example:

`pytest test_strict.py 2>&1 | grep -i "unknown\|error" | head -2 || echo "strict-markers caught the undeclared marker"`

Execute tests while showing print output:

`pytest -s`

Note: `test_strict.py` deliberately applies an unregistered marker to show how `--strict-markers` catches configuration mistakes. This collection error is anticipated.

## Sample Output

When executing `pytest test_collections.py -v`, the terminal shows the following output:

```text
test_collections.py::test_list_equality PASSED
test_collections.py::test_list_contents PASSED
test_collections.py::test_dict_equality PASSED
test_collections.py::test_set_operations PASSED

========================= 4 passed in 0.01s =========================
```

This confirms that all four collection tests completed successfully.

## Expected Output

- Collection assertions succeed when actual and expected results match.
- Floating-point checks operate accurately with `pytest.approx`.
- Tests are structured and run properly inside test classes.
- Declared markers enable targeted test execution.
- Skipped tests are reported as `SKIPPED`.
- Anticipated failures are reported as `XFAIL`, whereas unexpected passes may appear as `XPASS`.
- The pytest configuration applies the defined settings automatically.