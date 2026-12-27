# Lab 06 – Mocking and Test Doubles

This lab explores mocking and test doubles in Python with `unittest.mock` and `pytest`. It illustrates how to substitute real dependencies with mock objects, dictate return values, trigger simulated exceptions, patch methods, and confirm function calls throughout testing.

## Topics Covered

- Building mock objects with `unittest.mock.Mock`
- Defining mock return values via `return_value`
- Producing varied outcomes with `side_effect`
- Applying `side_effect` alongside exceptions and functions
- Patching functions and external dependencies via `patch`
- Patching class methods using `patch.object`
- Checking mock interactions with `assert_called()` and `assert_called_once()`
- Mocking time-sensitive functions
- Verifying retry logic and simulated failures
- Recognizing the right place to apply patches when importing dependencies

## Files Included

- `weather.py` – Implements weather-related code for testing.
- `test_problem.py` – Illustrates the initial testing challenge.
- `test_solution_preview.py` – Illustrates a proposed testing approach.
- `test_mock_basics.py` – Illustrates fundamental mock objects.
- `payment.py` – Provides payment gateway and order processing examples.
- `test_payment.py` – Verifies payment processing behavior.
- `payment_2.py` – Provides an alternate payment gateway implementation.
- `test_patch_method.py` – Illustrates patching a class method.
- `test_patch_method_2.py` – Verifies the alternate payment implementation via `patch.object`.
- `return_value_example.py` – Provides an example for setting return values.
- `test_return_value_example.py` – Verifies the return value example.
- `test_return_values.py` – Illustrates supplying multiple return values through `side_effect`.
- `notifications.py` – Implements notification-related code.
- `test_notifications.py` – Verifies notification behavior with mocks.
- `date_utils.py` – Implements date and time helper functions.
- `test_date_utils.py` – Illustrates patching date-sensitive code.
- `test_weather_decorator.py` – Illustrates patching via a decorator.
- `app.py` – Illustrates importing a module before patching its dependency.
- `app2.py` – Illustrates importing a function directly before patching.
- `test_verify_calls.py` – Illustrates checking mock function invocations.
- `test_verify_payment.py` – Verifies payment logic and mock interactions.
- `test_mock_exceptions.py` – Illustrates triggering exceptions with mocks.
- `retry.py` – Implements a retry mechanism for failed operations.
- `test_retry.py` – Verifies retry behavior using mock side effects.
- `test_mock_time.py` – Illustrates mocking the system clock.
- `test_side_effect_func.py` – Illustrates assigning a function as a mock side effect.

## How to Run

Execute all tests:

`pytest -v`

Execute a single test file:

`pytest test_mock_basics.py -v`

Execute exception-handling tests:

`pytest test_mock_exceptions.py -v`

Execute retry tests:

`pytest test_retry.py -v`

Execute time-mocking tests:

`pytest test_mock_time.py -v`

Execute dynamic side-effect tests:

`pytest test_side_effect_func.py -v`

## Sample Output

Result of executing `pytest test_mock_time.py -v`:

```text
test_mock_time.py::test_mocked_time PASSED 

============================== 1 passed in 0.04s ===============================
```

Result of executing `pytest -v`:

```text
collected 25 items                                                                                                                                   

test_date_utils.py::test_report_name PASSED                                                                                                    [  4%]
test_mock_basics.py::test_mock_returns_configured_value PASSED                                                                                 [  8%]
test_mock_basics.py::test_mock_accepts_any_call PASSED                                                                                         [ 12%]
test_mock_basics.py::test_mock_attributes PASSED                                                                                               [ 16%]
test_mock_exceptions.py::test_handles_gateway_failure PASSED                                                                                   [ 20%]
test_mock_time.py::test_mocked_time PASSED                                                                                                     [ 24%]
test_notifications.py::test_notify_user_without_sending_email PASSED                                                                           [ 28%]
test_patch_method.py::test_patch_gateway_method PASSED                                                                                         [ 32%]
test_patch_method_2.py::test_patch_gateway_method PASSED                                                                                       [ 36%]
test_payment.py::test_order_processing PASSED                                                                                                  [ 40%]
test_problem.py::test_weather_description PASSED                                                                                               [ 44%]
test_retry.py::test_succeeds_after_retries PASSED                                                                                              [ 48%]
test_return_value_example.py::test_get_username PASSED                                                                                         [ 52%]
test_return_values.py::test_multiple_return_values PASSED                                                                                      [ 56%]
test_side_effect_func.py::test_dynamic_side_effect PASSED                                                                                      [ 60%]
test_solution_preview.py::test_hot_weather PASSED                                                                                              [ 64%]
test_solution_preview.py::test_freezing_weather PASSED                                                                                         [ 68%]
test_verify_calls.py::test_was_called PASSED                                                                                                   [ 72%]
test_verify_calls.py::test_was_called_once PASSED                                                                                              [ 76%]
test_verify_calls.py::test_called_with_arguments PASSED                                                                                        [ 80%]
test_verify_calls.py::test_call_count PASSED                                                                                                   [ 84%]
test_verify_payment.py::test_processor_charges_correct_amount PASSED                                                                           [ 88%]
test_verify_payment.py::test_processor_does_not_charge_on_invalid PASSED                                                                       [ 92%]
test_weather_decorator.py::test_pleasant_weather PASSED                                                                                        [ 96%]
test_weather_decorator.py::test_cold_weather PASSED                                                                                            [100%]

============================== 25 passed in 0.15s ===============================
```

## Expected Output

Every test passes when mock objects, return values, simulated exceptions, patched dependencies, and test criteria are set up properly. Mocking enables tests to execute without depending on live external services or dependencies.