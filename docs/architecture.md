# Chapterchop - architecture description
___


- [1. Project overview](#1-project-overview)
- [2. Processing pipeline](#2-processing-pipeline)
- [3. Data model](#3-data-model)
- [4. Component contracts](#4-component-contracts)
- [5. CLI](#5-cli)
- [6. Error model](#6-error-model)
- [7. Testing](#7-testing)

___


# 1. Project overview

Chapterchop is designed to be used both as a package and as a standalone tool that can be run directly from the CLI.
The project's architecture formally defines the core functionality of individual components through protocols, while leaving implementation details and algorithms to individual implementations. The application is modular, separating the responsibilities of individual components.

The only system dependency that extends beyond the Python virtual environment is [FFmpeg](https://www.ffmpeg.org/).

The project is open source and released under the GPL-2.0-or-later license.


## Project goals

Chapterchop is intended to:

- process only offline audio data
- act in a deterministic and repeatable manner
- follow the protocol-first approach
- present a coherent and clear structure
- maintain clean, modern, statically typed code
- provide practical utility


## Non-goals

Chapterchop intentionally does not:

- download media
- stream audio
- fetch remote metadata
- provide plugin infrastructure


## Design principles

- simplicity
- readability
- composability
- explicit contracts
- implementation flexibility
- no hidden orchestration
- minimal dependencies

Chapterchop components are expected to behave in a conceptually immutable manner.
Operations such as slicing or exporting should not mutate existing AudioData instances and should instead create new objects or side effects explicitly defined by the component contract.


## Public API

Only documented protocols, domain models, and explicitly exported implementations should be considered stable public API.


# 2. Processing pipeline

## Main workflow

The main workflow is based on an analysis of the source audio material.
The analysis method depends on the specific implementation of the `Analyzer` component used.

The audio data is processed sequentially by successive system components according to the following scheme:

```
AudioData ──> Analyzer ──> Cutter ──> Writer
```

1. Audio is loaded into an `AudioData` object.
2. The selected `Analyzer` defines the boundaries of the audio division based on its algorithm and creates a list of `Chapter` objects that define individual segments. Each implementation of the `Analyzer` can use its own algorithm for determining chapters (e.g., dividing into equal parts, detecting silence, using internal MP3 chapter markers, etc.).
3. Cutter creates a list of `Segment` objects based on the provided list of `Chapter` objects and the source audio. The `Segment` objects contain separate instances of `AudioData` representing the specified sections. Different implementations of the component may vary in terms of the validation rules they use and the strictness of their coverage of the source audio segments (e.g., regarding gaps between tracks, overlapping tracks, etc.).
4. The selected `Writer` consumes a list of `Segment` objects and stores audio data according to its implementation (e.g., writing individual files to a directory, writing to multiple directories, writing with compression, etc.).


## CLF-based workflow

CLF (Chapter List File) is a text-based data format that describes the list of chapters within an audio file (see: [Chapter List File (CLF)](#chapter-list-file-clf)).

The CLF-based workflow combines two independent inputs:
```
AudioData ──┐
            ├──> ChapterListAnalyzer ──> Cutter ──> Writer
ClfParser ──┘
```
`AudioData` and `ClfParser` are independent inputs to `ChapterListAnalyzer`.
`ChapterList` object created by `ClfParser` is used to initialize the `ChapterListAnalyzer` instance, while `AudioData` is passed as an argument to the `analyze` method (just like in any other implementation of the `Analyzer` component).

`ChapterListAnalyzer` combines the relevant audio and chapter-definition information to produce chapters for downstream processing.


# 3. Data model

> NOTE: Domain model invariants are validated in the __post_init__ method of the respective model. Other validations regarding data correctness in a specific processing context take place at the input of the processing components.

## AudioData

**Language Construct:** typing.Protocol, runtime_checkable

**Role:** Abstract representation of audio data.

**Location:** chapterchop/audio_data/protocols.py

**API contract:**

Contains:
- @property: `duration_ms(self) -> int`
- @property: `channels(self) -> int | None`
- @property: `sample_rate(self) -> int | None`

Performs:
- `slice(start_ms: int, end_ms: int) -> Self`

Semantic details:
- `start_ms` is inclusive
- `end_ms` is exclusive
- 0 <= `start_ms` < `end_ms` <= `duration_ms`
- invalid ranges should raise an appropriate exception

**Optional features:**

Implementations do not have to, but may support data export functionality (see: [WritableAudioData](#writableaudiodata)).

Implementations do not have to, but may provide convenience constructors for loading audio from files.
When supported, to ensure consistency across implementations, the recommended API is:
```python
    @classmethod
    def from_file(cls, path: str | PathLike[str]) -> Self:
        ...
```

**Reference implementation:** PydubAudioData (chapterchop/audio_data/pydub.py)

> For PydubAudioData, the project does not use the original [pydub](https://github.com/jiaaro/pydub), as it is no longer maintained. Instead, it relies on [pozalabs-pydub](https://github.com/pozalabs/pydub/), an actively maintained fork that ensures compatibility with newer versions of Python.

**Notes:**

The `AudioData` protocol specifies only the minimum requirements that an audio container must meet to be compatible with the other parts of the package. However, concrete `AudioData` implementations, in addition to the fields and methods defined by the protocol, must store audio data in an appropriate manner (e.g., for the `PydubAudioData` implementation the data container is the `pydub.AudioSegment` structure). To maintain the readability and predictability of the application, the content of `AudioData` is expected to be immutable, and any operations on the audio, in particular cutting, should result in the creation of new objects.


## WritableAudioData

**Language Construct:** typing.Protocol, runtime_checkable

**Role:** Optional capability for AudioData implementations that support exporting.

**Location:** chapterchop/audio_data/protocols.py

**API contract:**

Performs:
- `export(self, output_path: str | PathLike[str], format: str) -> None`

Semantic details:
- `output_path` specifies the full destination path
- backend failure should raise exception


## Chapter

**Language Construct:** dataclass

**Role:** Logical representation of a chapter.

**Location:** chapterchop/models/chapter.py

**API contract:**

Contains:
- `start_ms: int`
- `end_ms: int`
- `title: str | None = None`
- `metadata: frozendict[str, str] = frozendict()`

Semantic details:
- `start_ms` is inclusive
- `end_ms` is exclusive
- 0 <= `start_ms` < `end_ms`

**Notes:**

Stores the start and end timestamps of a specific part of the source audio file that should be treated as a separate chapter.
Does not contain audio data.


## Segment

**Language Construct:** dataclass

**Role:** Logically links the audio data to the chapter that describes it.

**Location:** chapterchop/models/segment.py

**API contract:**

Contains:
- `audio: AudioData`
- `chapter: Chapter`


## ChapterEntry

**Language Construct:** dataclass

**Role:** Immutable representation of a single entry from an external chapter list.

**Location:** chapterchop/models/chapter_entry.py

**API contract:**

Contains:
- `start_ms: int`
- `title: str | None = None`

Semantic details:
- `start_ms` >= 0
- `start_ms` is inclusive
- `title` is non-empty str or None

**Notes:**

`start_ms` represents the beginning of a logical chapter rather than an arbitrary cut position.
For the `title` field the value:`""` (empty string) is not allowed, it should be normalized to None instead.


## ChapterList

**Language Construct:** dataclass

**Role:** Represents a typical chapter list describing the content of an audio recording.

**Location:** chapterchop/models/chapter_list.py

**API contract:**

Contains:
- `entries: tuple[ChapterEntry, ...]`

Semantic details:
- the elements of the `entries` tuple are sorted by `ChapterEntry.start_ms` in ascending order
- `entries` contains `ChapterEntry` objects with different `start_ms` values, duplicates are not allowed

**Notes:**

`ChapterList` provides a typical description of how audio is divided into chapters.
For the CLF-based workflow, `ChapterList` provides chapter start positions and optional titles to `ChapterListAnalyzer`, which derives the resulting `Chapter` boundaries according to its implementation-specific rules.
Regardless of the input data source (CLF file, external data importers, higher-level system components), all normalization and transformation must take place at an earlier stage, before the `ChapterList` is created. `ChapterList` is the final result of previous processing, once created it should not be modified.


## Chapter List File (CLF)

**Language Construct:** external file / data source

**Role:** A plain-text data format designed to represent `ChapterList` data.

**Specification:** docs/formats/clf-v1.md

**Description:**

Chapter List File (CLF) formalizes the syntax of a text file representing a typical list of tracks within an audio file, according to the following schema:
```
00:00 Intro
03:18 Chapter 1
08:22 Chapter 2
15:49 Chapter 3
20:11 Summary
```
See: [docs/formats/clf-v1.md](https://github.com/jkwozniak/chapterchop/blob/main/docs/formats/clf-v1.md) for details.


# 4. Component contracts

## Analyzer

**Language Construct:** typing.Protocol, runtime_checkable

**Role:** Determines the boundaries for dividing the audio into chapters.

**Location:** chapterchop/analyzers/base.py

**API contract:**

Performs:
- `analyze(self, audio: AudioData) -> list[Chapter]`

Semantic details:
- may return empty list if no relevant segments are found
- may raise `AnalyzerError` for input that is invalid or cannot be meaningfully analyzed

**Reference implementation:** EvenSplitAnalyzer (chapterchop/analyzers/even_split.py)

**Other available implementations:**
- ChapterListAnalyzer (chapterchop/analyzers/chapter_list.py)

**Notes:**

Implementations may use arbitrary strategies (e.g. silence detection, fixed splits, external metadata) and may optionally attach additional chapter metadata such as titles or tags. Returned chapters have to be valid, i.e. 0 <= `start_ms` < `end_ms` <= `audio.duration_ms`.
The contract does not specify the detailed rules for dividing the audio into chapters, such as the number of chapters, full coverage of the audio material, the absence/presence of breaks between chapters, or overlapping chapters, which depend on the specific implementation.
Implementations should behave deterministically for identical input data and configuration.


## Cutter

**Language Construct:** typing.Protocol, runtime_checkable

**Role:** Splits audio data into physical segments based on chapter boundaries provided as input.

**Location:** chapterchop/cutters/base.py

**API contract:**

Performs:
- `cut(self, audio: AudioData, chapters: list[Chapter]) -> list[Segment]`

Semantic details:
- each segment created contains audio corresponding to the portion specified by `chapter.start_ms` and `chapter.end_ms` in the original audio source material
- each input `Chapter` results in exactly one `Segment` in output
- the result is sorted by `chapter.start_ms`
- should return `[]` if provided list of chapters is empty
- may raise `CutterError` for invalid input


**Reference implementation:** SimpleCutter (chapterchop/cutters/simple.py)

**Notes:**

Operation must not mutate the provided audio object or the list of chapter definitions.
The contract does not specify the detailed validation rules. Handling of gaps or overlapping chapters is not guaranteed by the contract and depends on the implementation.


## Writer

**Language Construct:** typing.Protocol, runtime_checkable

**Role:** Exports audio segments as files in the local filesystem.

**Location:** chapterchop/writers/base.py

**API contract:**

Performs:
- `write(self, segments: list[Segment]) -> list[Path]`

Semantic details:
- creates one output file for each input `Segment`
- returns a list of paths to the created output files
- returns `[]` when provided with an empty segment list
- may raise `WriterError` if exporting fails or the input data is invalid

**Reference implementation:** `DirectoryWriter` (`chapterchop/writers/directory.py`)

**Notes:**

The `write` method does not receive export configuration parameters directly. Configuration should instead be stored in the `Writer` instance itself.
Typical implementations are expected to use the `WritableAudioData.export` method and raise `WriterError` if `Segment.audio` does not implement the `WritableAudioData` protocol. However, this is not a strict protocol requirement, and alternative implementation strategies are allowed when justified by the design.
Implementations are encouraged to behave deterministically for identical input data and configuration.


## Component compatibility

**Protocol compatibility intentionally does not imply behavioral compatibility between all implementations.**

Protocols define structural compatibility, however different implementations may impose stricter behavioral constraints. This could lead to situations where certain implementations of components are not compatible with one another.
For instance `SimpleCutter` as input expects a list of chapters that fully cover the source audio material, whereas some implementations of `Analyzer` may return a chapter list that does not meet this requirement.

For this reason:

* Each new component implementation should contain a meaningful docstring description and clearly define valid input and output data.
* Data validation should take place at component boundaries.
* Individual implementations, besides contract tests, should have additional unit tests verifying their compliance with the declared behavior (see: [7. Testing](#7-testing)).
* If a new implementation of a component does not work correctly with other currently available components, its creator should provide at least one set of implementations of the remaining components that could together create a functional data flow.


# 5. CLI

The CLI acts as a thin application/orchestration layer over the library
components.

Its responsibilities include:

- parsing command-line arguments,
- selecting the appropriate workflow,
- constructing workflow components,
- passing configuration and intermediate results between components,
- reporting processing information,
- translating Chapterchop exceptions into CLI exit status.

The CLI does not implement audio processing or domain logic.


# 6. Error model

Chapterchop defines a small, explicit exception hierarchy centered around the `ChapterChopError` base class. The goal of the error model is to provide predictable public failure semantics while remaining independent from backend-specific exceptions.

The project distinguishes between two broad categories of errors: processing constraint errors and component errors.


### Processing constraint errors

This category represents violations of semantic constraints required by a specific processing context or implementation.

Examples include:
* chapters exceeding audio bounds,
* chapter lists exceeding audio bounds,
* presence of gaps between chapters,
* presence of overlapping chapters,
* lack of full audio coverage by chapter list.

Processing constraint errors indicate that otherwise valid data does not meet the semantic requirements of a specific processing context or component implementation.


### Component errors

Component errors represent failures in operations performed by processing components.

Examples include:

* analyzer failures,
* cutting failures,
* writer/export failures,
* audio backend or decoding failures.

Each major pipeline component exposes its own top-level exception type:

* `AnalyzerError`
* `CutterError`
* `WriterError`
* `ClfParserError`

Audio backend and representation failures are exposed via:

* `AudioBackendError`

This allows callers to handle failures at an appropriate architectural level without depending on backend-specific exception types.


## Exception wrapping

Chapterchop components are encouraged to wrap lower-level exceptions raised by external libraries, subprocesses, or backend-specific implementations.

For example:

* ffmpeg execution failures,
* pydub decoding errors,
* filesystem export errors,
* invalid backend state.

Wrapped exceptions should:

* preserve the original exception via `raise ... from ...`,
* expose a stable Chapterchop exception type,
* avoid leaking backend-specific implementation details into the public API.

This approach keeps the public error model deterministic and consistent while still retaining full debugging context.

The exception hierarchy may expand over time as new processing features and validation rules are introduced.


# 7. Testing

The project uses `pytest` as the primary framework for automated testing.

The test suite is organized to clearly separate:

* reusable testing infrastructure,
* static test resources (assets),
* unit tests,
* integration tests,
* end-to-end functional tests.

The testing strategy and test scenarios for integration and end-to-end tests are documented in `docs/testing/`.

Simplified test directory tree:

```
tests
├── assets           # static test resources
│   ├── audio
│   └── clf
├── e2e              # end-to-end functional tests
├── integration      # integration tests
├── support          # reusable testing infrastructure
│   ├── assets
│   ├── factories
│   ├── fakes
│   ├── fixtures
│   └── stubs
└── unit             # unit tests
    ├── analyzers
    ├── audio_data
    ├── clf_parser
    ├── cli
    ├── cutters
    └── writers
```

## Testing Infrastructure

Reusable testing utilities are stored in `tests/support/`.
This directory contains helper code shared across multiple test modules, including:

* fixtures,
* factories,
* stubs,
* helper functions,
* assets registry,
* and other reusable testing utilities.

`tests/support/` contains executable test support code only.


## Test Assets

Static files used during testing are stored in `tests/assets/`.
This directory is intended for non-code resources such as:

* sample audio files,
* sample CLF files,
* corrupted media files,
* expected output data,
* and other filesystem-based test resources.

The `tests/assets/` directory stores static data, while `tests/support/assets/` contains a registry of all available assets in the form of Enum classes (`registry.py`) with a simple path resolver (`path_resolver.py`).


## Unit Tests

Unit tests verify individual components in isolation. They should verify all defined behaviors of a given component.  

Unit tests are grouped by component and divided into two types:

* **contract tests**, which verify compliance with protocol-level guarantees
* **implementation tests**, which verify behavior specific to a concrete implementation

This is reflected in the directory tree (conceptual scheme):
```
tests
└── unit
    └── <component>
        ├── contract
        └── <implementation>
```

Each individual feature or behavior of a component is verified using a separate test, the name of which describes the test case according to the following structure:

`test_<function_name>_<behavior>_<scenario>`

For example, a test inside `tests/unit/analyzers/even_split/test_even_split_analyzer.py` named: `test_init_raises_value_error_for_non_positive_parts` verifies that the `__init__` function of the `EvenSplitAnalyzer` component raises a `ValueError` if a non-positive number is passed as the `parts` argument.

## Contract vs Implementation testing

For each workflow component, there are two sets of unit tests - contract tests (common to all implementations of a given component) and tests specific to a particular implementation.

**Note:** The exception is `ClfParser` (a parser for Chapter List Files), which is not extensible, has only one implementation, and does not define an abstract contract.
For this reason `ClfParser` has a single, extensive test suite.


### Contract tests

Contract tests define the minimum behavioral guarantees required from all implementations of a given component. They verify only the guarantees, rules, and invariants defined by the protocol interface and its documented semantics.

Because most protocol semantics are expressed exclusively through docstrings, **contract tests are responsible for enforcing compliance with the established contract**. Therefore, any change to the protocol’s semantics must be reflected in the corresponding contract tests.

**Note:** The `AudioData` protocol intentionally exposes only a minimal behavioral surface. Contract tests therefore validate only protocol-visible semantics, while backend-specific audio representation details are verified at the implementation level.

Contract tests for a given component are defined in the file: 

`tests/unit/plural-component-name/contract/test_component-name_contract.py` 

(for instance: `tests/unit/analyzers/contract/test_analyzer_contract.py` for the `Analyzer` component).

Parametrized pytest fixtures, stored in:

`tests/support/fixtures/plural-component-name.py` (for instance: `tests/support/fixtures/analyzers.py`)  

are used to automatically apply contract test cases to all registered implementations.  
These fixtures use the component factories defined in:

`tests/support/factories/plural-component-name.py` (for instance: `tests/support/factories/analyzers.py`) 

which provide a unified instantiation interface for given component across all implementations (see example below). 

A given implementation is included in contract tests (and thus registered as available) by adding its factory function to the `COMPONENT-NAME_FACTORIES` list in the `tests/support/fixtures/plural-component-name.py` (see example below).  
To avoid code redundancy, simple contract fixtures are typically generated from parametrized factory helpers (`tests/support/fixtures/helpers.py`). Implementations requiring pytest-managed runtime resources define their fixtures explicitly instead.


**Example - `Analyzer` component:**

| Role                              | File                                                      |
|-----------------------------------|-----------------------------------------------------------|
| Component contract                | `chapterchop/analyzers/base.py`                           |
| Contract tests                    | `tests/unit/analyzers/contract/test_analyzer_contract.py` |
| Fixtures and factory list         | `tests/support/fixtures/analyzers.py`                     |
| Component factory implementations | `tests/support/factories/analyzers.py`                    |
| Fixture helpers                   | `tests/support/fixtures/helpers.py`                       |

`Analyzer` component fixture definition (`tests/support/fixtures/analyzers.py`):
```
analyzer = simple_parametrized_fixture_factory(
    ANALYZER_FACTORIES,
)
```
List of available `Analyzer` implementation factories (`tests/support/fixtures/analyzers.py`):
```
ANALYZER_FACTORIES: list[AnalyzerFactory] = [
    make_chapter_list_analyzer,
    make_even_split_analyzer,
]
```
In the example above:
* `analyzer` - a fixture name
* `simple_parametrized_fixture_factory` - helper fixture factory (common for various components) used to generate component fixtures based on simple, zero-argument component factories (defined in `tests/support/fixtures/helpers.py`)
* `make_chapter_list_analyzer`, `make_even_split_analyzer` - component factories for particular `Analyzer` implementations (defined in `tests/support/factories/analyzers.py`)

A fixture defined in this way is made available for component contract tests by exposing it inside the `tests/unit/analyzers/contract/conftest.py` file:
```
from support.fixtures.analyzers import analyzer

__all__ = ["analyzer"]
```
As a result, for all contract tests defined in the `tests/unit/analyzers/contract/test_analyzer_contract.py` that use the `analyzer` fixture, pytest automatically creates separate test cases for all registered implementations of the `Analyzer` component (in this case, for the `ChapterListAnalyzer` and `EvenSplitAnalyzer` instances).


### Implementation tests

Implementation-specific tests should be stored in: 

`tests/unit/plural-component-name/implementation-name/test_implementation-name_component-name.py` 

(for instance: `tests/unit/analyzers/even_split/test_even_split_analyzer.py`).  
The implementation-specific component fixture is typically defined in the: 

`tests/support/fixtures/plural-component-name.py` (for instance: `tests/support/fixtures/analyzers.py`).  

However, when the fixture is only a wrapper for the constructor call, it could be placed directly in the test file.

**Example - `EvenSplitAnalyzer` implementation:**

| Role                    | File                                                          |
|-------------------------|---------------------------------------------------------------|
| Implementation source   | `chapterchop/analyzers/even_split.py`                         |
| Implementation tests    | `tests/unit/analyzers/even_split/test_even_split_analyzer.py` |
| Fixture                 | `tests/unit/analyzers/even_split/test_even_split_analyzer.py` |

`EvenSplitAnalyzer` fixture is just a basic constructor invocation:
```
@pytest.fixture
def analyzer() -> EvenSplitAnalyzer:
    return EvenSplitAnalyzer(parts=4)
```
Since it uses a hard-coded parameter value, placing it together with the test definitions can be helpful in understanding the test case logic. For this reason, the fixture is placed directly alongside the test definitions.


### Integration Tests

Integration tests verify that multiple Chapterchop components cooperate correctly.

//TODO


### End-to-End (E2E) Tests

E2E tests verify Chapterchop from the perspective of its users.

//TODO


## Typing policy for tests

Chapterchop uses strict mypy checking for production code located in `src/`.
Test code is intentionally excluded from strict type checking. This decision avoids excessive complexity caused by pytest's highly dynamic fixture model and keeps test code focused on readability and behavioral validation rather than static typing constraints.
Type annotations in tests are still encouraged where they improve clarity, but strict mypy compliance is not required for the test suite.
