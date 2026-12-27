# Lab 07 – Code Coverage and Quality Metrics

This lab explores code coverage and branch coverage in Python with `pytest` and `pytest-cov`. It illustrates how to track test coverage, spot untested code, and refine test cases to reach stronger coverage.


## Topics Covered

- Tracking code coverage via `pytest-cov`
- Producing terminal coverage reports
- Spotting uncovered lines in coverage output
- Producing HTML coverage reports
- Refining test cases to reach 100% code coverage
- Grasping the concept of branch coverage
- Spotting missed branches
- Authoring thorough test cases to reach 100% branch coverage

## Files Included

- `shipping.py` – Implements shipping fee calculation and free shipping eligibility functions.
- `test_shipping.py` – Illustrates fundamental test cases for shipping calculations.
- `test_shipping_complete.py` – Provides extra test cases to reach full code coverage.
- `access.py` – Implements a function that verifies user access according to role and account status.
- `test_access_weak.py` – Illustrates basic tests with partial branch coverage.
- `test_access_complete.py` – Provides thorough test cases to reach 100% branch coverage.

## How to Run

**Execute all tests:**

`pytest -v`

**Execute shipping tests with code coverage:**

`pytest --cov=shipping test_shipping.py`

**Show uncovered lines in the coverage report:**

`pytest --cov=shipping --cov-report=term-missing test_shipping.py`

**Create an HTML coverage report:**

`pytest --cov=shipping --cov-report=html test_shipping.py`

**Execute complete shipping tests:**

`pytest --cov=shipping --cov-report=term-missing test_shipping_complete.py`

**Execute basic access tests:**

`pytest --cov=access --cov-report=term-missing test_access_weak.py`

**Execute access tests with branch coverage:**

`pytest --cov=access --cov-branch --cov-report=term-missing test_access_weak.py`

**Execute complete access tests with branch coverage:**

`pytest --cov=access --cov-branch --cov-report=term-missing test_access_complete.py`

## Sample Output

Result of executing the complete shipping tests `pytest --cov=shipping --cov-report=term-missing test_shipping_complete.py`:

```text
test_shipping_complete.py .....                                                                                                                [100%]

=================================================================== tests coverage ===================================================================
__________________________________________________ coverage: platform darwin, python 3.13.3-final-0 __________________________________________________

Name          Stmts   Miss  Cover   Missing
-------------------------------------------
shipping.py      11      0   100%
-------------------------------------------
TOTAL            11      0   100%
================================================================= 5 passed in 0.04s ==================================================================
```

Result of executing the complete access tests with branch coverage `pytest --cov=access --cov-branch --cov-report=term-missing test_access_complete.py`:

```text
test_access_complete.py ....                                                                                                                   [100%]

=================================================================== tests coverage ===================================================================
__________________________________________________ coverage: platform darwin, python 3.13.3-final-0 __________________________________________________

Name        Stmts   Miss Branch BrPart  Cover   Missing
-------------------------------------------------------
access.py       5      0      2      0   100%
-------------------------------------------------------
TOTAL           5      0      2      0   100%
================================================================= 4 passed in 0.04s ==================================================================
```

## Expected Output

Every test case passes properly. The complete shipping test suite reaches 100% code coverage, whereas the complete access test suite reaches 100% branch coverage.