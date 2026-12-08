# Test case description format

To ensure consistency, clarity, and traceability throughout the project, all test scenarios should be described in the same way. 
When adding descriptions of new test scenarios, use the template below and fill it out according to the provided guidelines.

```markdown
### <ID> — <Title>

#### Objective 

 - <What behavior or contract is being verified and why?>

#### Preconditions

 - <Required initial state and conditions that must be satisfied before the procedure begins.>

#### Input

 -<Input data and relevant parameters used in the scenario.>

#### Workflow

<Description of the operations performed during the test, in the order they are executed.>

#### Expected Result

<Observable conditions that define a successful outcome.>
```

- **ID** — A unique and stable identifier. Use `INT` or `E2E` prefixes followed by a sequential number (e.g. `INT-001`). Do not change an assigned ID when a scenario is moved or renamed.

- **Title** - Use a title that describes the essence of the test in the simplest and shortest way possible.
---

# Integration tests


### INT_001 — Equal splitting

#### Objective

 - Verify a simple workflow that divides audio into equal parts.

#### Preconditions

 - FFmpeg installed

#### Input

 - A 4-second WAV audio file consisting of four consecutive
1-second sections, each containing a distinct frequency
(`AudioAsset.TONE_4_PARTS_OF_DISTINCT_FREQUENCIES_MONO_WAV`)

#### Workflow

1. Load the audio file using PydubAudioData.
2. Pass it to EvenSplitAnalyzer and split into 4 parts.
3. Pass the resulting chapters to SimpleCutter.
4. Pass the segments to DirectoryWriter.
5. Verify the saved files.

#### Expected Result

1. Exactly 4 chapters has been created.
2. The created chapters have the expected boundaries.
3. Exactly 4 segments has been created.
4. Exactly 4 audio files has been created.
5. The created files are valid audio files.
6. The contents of each output file match the corresponding fragment of the source audio.
7. File numbering preserves the original order of the source file's contents.

---

### INT_002 — CLF based splitting

#### Objective 

 - Verify a simple workflow that splits audio based on a CLF file.

#### Preconditions

 - FFmpeg installed

#### Input

 - A 4-second WAV audio file consisting of four consecutive
1-second sections, each containing a distinct frequency
(`AudioAsset.TONE_4_PARTS_OF_DISTINCT_FREQUENCIES_MONO_WAV`)
 - A corresponding CLF file 
(`ClfAsset.VALID_4_PARTS_OF_DISTINCT_FREQUENCIES`)

#### Workflow

1. Load the audio file using PydubAudioData.
2. Load the CLF file using ClfParser.
3. Pass AudioData and ChapterList to ChapterListAnalyzer.
4. Pass the resulting chapters to SimpleCutter.
5. Pass the segments to DirectoryWriter.
6. Verify the saved files.

#### Expected Result

1. ChapterList containing exactly 4 chapter entries has been created.
2. Exactly 4 chapters has been created.
3. The created chapters have the expected boundaries.
4. Exactly 4 segments has been created.
5. Exactly 4 audio files has been created.
6. The created files are valid audio files.
7. The contents of each output file match the corresponding fragment of the source audio.
8. File numbering preserves the original order of the source file's contents.

---

# End-to-End tests

### E2E-001 — Default equal splitting

#### Objective 

 - Verify that a user can split an audio file using the default CLI behaviour.

#### Preconditions

 - FFmpeg installed

#### Input

 - A 4-second WAV audio file consisting of four consecutive
1-second sections, each containing a distinct frequency
(`AudioAsset.TONE_4_PARTS_OF_DISTINCT_FREQUENCIES_MONO_WAV`)

#### Workflow

1. Execute the CLI using the input audio file and an output directory.
2. Verify the command result and generated output.

#### Expected Result

1. The command completes successfully.
2. The returned exit code value is 0.
3. Exactly 4 audio files has been created in the specified directory.
4. All output files are valid audio files.
5. All output files are of the same length.
6. The output files preserve the original order of the audio content.

___

### E2E-002 — Explicit equal splitting

#### Objective 

 - Verify that a user can specify the requested number of output parts through the CLI.

#### Preconditions

 - FFmpeg installed

#### Input

 - A 4-second WAV audio file consisting of four consecutive
1-second sections, each containing a distinct frequency
(`AudioAsset.TONE_4_PARTS_OF_DISTINCT_FREQUENCIES_MONO_WAV`)
- Requested number of parts: 2

#### Workflow

1. Execute the CLI with the input audio file, output directory and explicit number of parts.
2. Verify the command result and generated output.

#### Expected Result

1. The command completes successfully.
2. The returned exit code value is 0.
3. Exactly 2 valid audio files are created.
4. The output files are of the same length.
5. The output files preserve the original order of the audio content.

___

### E2E-003 — CLF-based splitting

#### Objective 

 - Verify that a user can split an audio file using a CLF chapter definition through the CLI.

#### Preconditions

 - FFmpeg installed

#### Input

  - A 4-second WAV audio file consisting of four consecutive
1-second sections, each containing a distinct frequency
(`AudioAsset.TONE_4_PARTS_OF_DISTINCT_FREQUENCIES_MONO_WAV`)
 - A corresponding CLF file 
(`ClfAsset.VALID_4_PARTS_OF_DISTINCT_FREQUENCIES`)

#### Workflow

1. Execute the CLI with the input audio file, CLF file and output directory.
2. Verify the command result and generated output.

#### Expected Result

1. The command completes successfully.
2. The returned exit code value is 0.
3. Exactly 4 valid audio files are created.
4. The output files preserve the original order of the audio content.
