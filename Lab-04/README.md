# Lab 04 – Fixtures and Test Data Management

This lab focuses on using pytest fixtures to organize test data and manage test setup and cleanup processes. It explores how fixtures can be reused across multiple tests, how different fixture scopes work, and how to create flexible test data using factory fixtures.

## Topics Covered

- Defining reusable fixtures with the `@pytest.fixture` decorator.
- Understanding how setup and teardown processes work in testing.
- Using `yield` to handle resource cleanup automatically.
- Exploring different fixture scopes: function, class, module, and session.
- Sharing fixtures between test modules through `conftest.py`.
- Building factory fixtures to generate customized test data.
- Maintaining test independence and reusing test resources efficiently.

## Files Included

- `bank.py` – Implements a BankAccount class with deposit and withdrawal functionality.
- `conftest.py` – Provides common fixtures for creating accounts and sample user data.
- `test_before.py` – Shows how test setup is handled manually without using fixtures.
- `test_after.py` – Demonstrates how fixtures reduce repeated setup code across tests.
- `test_teardown.py` – Explores resource cleanup through the `yield` statement.
- `test_db_style.py` – Simulates database connection and disconnection using fixtures.
- `test_scope.py` – Illustrates how function-level and module-level fixture scopes behave.
- `test_session.py` – Demonstrates fixtures that remain active throughout a test session.
- `test_shared_a.py` – Uses shared fixtures defined in `conftest.py`.
- `test_shared_b.py` – Shows how shared fixtures can also be accessed from another test module.
- `test_factory.py` – Introduces factory fixtures for generating test data.
- `test_factory_advanced.py` – Explores more advanced factory fixtures with customizable data and cleanup operations.

## How to Run the Tests

Execute all tests in the directory:

`pytest -v`

Run only one test module:

`pytest test_after.py -v`

Display setup and teardown messages during execution:

`pytest test_teardown.py -v -s`

Check how fixture scopes are executed:

`pytest test_scope.py -v -s`

Run tests that use session-scoped fixtures:

`pytest test_session.py -v -s`

Execute both modules that share fixtures:

`pytest test_shared_a.py test_shared_b.py -v`

## Sample Test Output

When executing `pytest test_after.py -v`, the terminal should produce output similar to this:

```text
test_after.py::test_deposit PASSED
test_after.py::test_withdraw PASSED

========================= 2 passed in 0.00s =========================
```

The result confirms that both test cases completed successfully using reusable pytest fixtures.

## Expected Results

By completing this lab, all test cases should run successfully. The fixtures should provide the necessary test data, manage setup and cleanup operations, and help ensure that each test runs independently without unnecessary repetition.