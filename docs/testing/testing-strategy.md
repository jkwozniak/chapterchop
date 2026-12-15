# Testing Strategy

## 1. Purpose

This document describes the testing strategy for Chapterchop. It focuses on the purpose and usage of tests rather than their technical implementation or infrastructure.


## 2. What Is Tested

Tests verify that Chapterchop fulfils its functional and technical requirements.

The main areas of verification include:

- **1. Component behavior** — individual components correctly implement their responsibilities and respect their contracts.
- **2. Component cooperation** — components work together correctly as part of the audio processing pipeline.
- **3. User-facing functionality** — the application provides the expected behavior through its CLI.
- **4. Output correctness** — generated audio segments and files correspond to the requested splitting operation.
- **5. Error handling** — invalid inputs and processing failures produce the expected results.
- **6. Package integrity** — the project can be built into valid distribution artifacts.

Tests use representative input data, including actual audio files and CLF files, to verify the expected behavior.


## 3. Test Types

Chapterchop uses three complementary levels of automated testing:
- **Unit Tests**
- **Integration Tests**
- **End-to-End Tests**

### 3.1. Unit Tests

Unit tests verify individual components in isolation.

They focus on component behavior, domain rules, input validation, and error handling. Dependencies are isolated where appropriate so that tests can concentrate on the behavior of the component under test.

### 3.2. Integration Tests

Integration tests verify that multiple Chapterchop components cooperate correctly.

They exercise selected processing workflows using real component implementations. Their purpose is to detect problems at component boundaries and verify that the complete processing pipeline produces correct results.

### 3.3. End-to-End (E2E) Tests

E2E tests verify Chapterchop from the perspective of its users.

They exercise complete application workflows through the public CLI and verify observable results, including process exit codes, generated files, and relevant output messages.


## 4. Test Scenarios and Test Implementations

Due to their simplicity and direct connection to the implementation, unit tests do not include additional descriptions; their behavior is described directly in the code through the name of the test function, which follows a consistent structure:

`test_<function_name>_<behavior>_<scenario>`

For example, a test inside `tests/unit/analyzers/even_split/test_even_split_analyzer.py` named: `test_init_raises_value_error_for_non_positive_parts` verifies that the `init` function of the `EvenSplitAnalyzer` component raises a `ValueError` if a non-positive number is passed as the `parts` argument.

However, integration and E2E tests are more complex and require precise definitions. For this reason, individual test cases are described in the form of test scenario definitions.

Test scenarios describe the expected behavior and the conditions under which it is verified. They are kept separate from the test code to provide a concise overview of the project's testing scope.

### 4.1. Scenario Definitions

Test scenarios identify the behavior being verified, relevant input conditions, and expected results.
Definitions are described in a consistent manner, following the simple test case specification format (which is defined rather as a template to be used than as a set of strict rules). Both the format description and the test scenarios are stored in: [docs/testing/test-scenarios.md](https://github.com/jkwozniak/chapterchop/blob/main/docs/testing/test-scenarios.md).


### 4.2. Test Implementations

Automated test implementations are located in:

**TODO:** Define the test directory structure and locations (e.g. `tests/unit/`, `tests/integration/`, `tests/e2e/`).

Test implementations should reflect the documented scenarios while avoiding unnecessary duplication of lower-level tests.

## 5. Running Tests Locally

Tests can be executed locally using the project's test environment.

**TODO:** Define the required environment setup and dependencies.

**TODO:** Define commands for running:
- All tests.
- Unit tests only.
- Integration tests only.
- E2E tests only.

Some tests may require external tools or system dependencies, such as FFmpeg.

**TODO:** Document any additional requirements for running integration and E2E tests.


## 6. Package Distribution and Installation Verification.

**TODO:** Add brief description.



## 7. Continuous Integration

Automated tests are executed as part of the project's Continuous Integration (CI) workflow.

CI provides an independent verification of changes submitted to the repository and helps prevent regressions from being merged.

The workflow includes:
- code quality checks and static analysis
- unit tests
- integration and E2E tests
- package build and distribution artifact validation

**TODO:** Define the CI workflow files, triggers, jobs, and the mapping between test types and CI jobs.

## 8. Test Architecture

The overall test architecture, including test types, their responsibilities, reusable test infrastructure, static test assets and development guidelines, is described in: [docs/architecture.md](https://github.com/jkwozniak/chapterchop/blob/main/docs/architecture.md).
