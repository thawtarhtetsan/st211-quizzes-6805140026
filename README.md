# st211-quizzes-6805140026

This repository serves as a collection of lab activities, quizzes, and practical assignments completed for the **192-211 Automated Software Testing** course. It includes Python coding exercises and hands-on examples of automated testing using the `pytest` framework.

The project is divided into separate folders based on lab and quiz numbers, allowing each activity to be accessed, managed, and reviewed more easily.

## Author Information

- **Name:** Thaw Tar Htet San
- **Student ID:** 68051400026

## Repository Structure

```text
st211-quizzes-github/
│
├── Lab-01/       # Introduction to Testing Fundamentals
├── Lab-02/       # Test Structure and Assertion Methods
├── Lab-03/       # Exploring Pytest Features
├── Lab-04/       # Fixture Management and Test Setup
├── Lab-05/       # Data-Driven and Parameterized Tests
├── Lab-06/       # Mocking Techniques and Test Doubles
├── Lab-07/       # Test Coverage and Code Quality
│
├── roman-calculator/   # Roman Numeral Calculator Testing
│
├── lab-mock-item/      # Basic Python Mocking Exercises
│
└── README.md
```

Each directory includes the relevant Python programs and test cases for its respective activity. Individual README files are also provided to describe the objectives, key concepts, and steps required to execute the exercises.

## Tools and Technologies

The following tools and technologies are used throughout the repository:

- **Python:** Used to develop the programs and testing exercises.
- **pytest:** Provides the framework for creating, organizing, and executing automated tests.
- **pytest-cov:** Used to analyze test coverage and evaluate which parts of the code are tested.
- **Git and GitHub:** Used to track project changes, maintain version history, and manage the source code repository.

## Development Setup

The development environment used for these exercises includes:

- **Operating System:** macOS
- **Python Version:** 3.13.3
- **Testing Framework:** pytest
- **Code Coverage Plugin:** pytest-cov (Lab-07)
- **Code Editor:** Visual Studio Code

## Executing the Tests

To run the exercises, first navigate to the directory of the lab or quiz you want to test.

For example, to execute all tests in Lab-01:

```bash
cd Lab-01
python -m pytest -v
```

To execute an individual test module:

```bash
python -m pytest test_calculator.py -v
```

To run the tests in Quiz-01:

```bash
cd quiz-01
python -m pytest -v
```

**Important:** Certain exercises are designed to demonstrate particular pytest configurations, testing behaviors, or expected test failures. For the correct commands and additional details, check the README.md provided in each respective folder.

## Key Learning Areas

The exercises and assignments in this repository provide practical experience with the following testing concepts:

- Fundamental testing principles and assertion techniques.
- Organizing test cases and maintaining test independence.
- Working with pytest markers, skip conditions, strict settings, and additional features.
- Managing fixtures, test preparation, cleanup procedures, and fixture scopes.
- Applying parameterization techniques and data-driven testing approaches.
- Using mocking, patching, and test doubles to isolate components during testing.
- Measuring code coverage, including statement and branch coverage.
- Developing, organizing, and running automated test cases.