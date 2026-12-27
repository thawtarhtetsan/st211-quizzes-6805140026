# Roman Numeral Converter

A Python program that converts Roman numeral strings (such as `XIV`) into standard integers (such as `14`), complete with an automated `pytest` test suite. It strictly validates input to catch invalid characters, disallowed subtraction pairs, and improper formatting.

## Features

- Converts standard Roman numerals (`I`, `V`, `X`, `L`, `C`, `D`, `M`) to integers.
- Enforces valid subtractive notation (`IV`, `IX`, `XL`, `XC`, `CD`, `CM`) and rejects invalid pairs (such as `VX`).
- Performs round-trip validation via `to_roman()` to catch malformed inputs like `IIII` or `XXC`.
- Handles lowercase and uppercase input automatically.
- Rejects empty strings and invalid characters with descriptive `ValueError` exceptions.
- Safe to import into test suites without triggering interactive prompts.
- Includes automated unit tests verifying valid conversions, boundary values, and invalid inputs.

## Files Included

- `roman.py` – Contains the conversion dictionaries (`values`, `allowed_subtract`), `convert()`, `to_roman()`, `convert_strict()`, and the interactive CLI entry point.
- `test_roman.py` – Contains `pytest` unit tests for `convert()` and `convert_strict()`, covering single digits, repeated digits, combined additive/subtractive numerals, the maximum standard boundary value (`3999`), and invalid inputs.

## Functions

- `convert(number)` – Translates a Roman numeral string into an integer while verifying valid characters and allowed subtraction rules.
- `to_roman(num)` – Converts an integer back into its canonical Roman numeral string representation.
- `convert_strict(number)` – Uppercases the input, rejects empty strings, runs `convert()`, and verifies the result using `to_roman()` to ensure the input matches standard Roman numeral notation.

## How to Run

### Run the converter interactively

```bash
python3 roman.py
