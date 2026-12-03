## ADDED Requirements

### Requirement: Claims stay within shown evidence
The paper SHALL NOT state guarantees about feedback correctness, hidden-test confidentiality or AI behaviour beyond what the technical validation or the classroom evaluation showed. Behaviour the system asks of a language model SHALL be worded as an instruction to the model. Test-confidentiality claims SHALL be limited to the failure reports shown directly to students.

#### Scenario: Reader checks the confidentiality claim
- **WHEN** a reader reads the contributions and P3/P4
- **THEN** the text says report filtering protects the reports shown to students, and that whether AI replies keep hidden tests secret was not evaluated

### Requirement: Related-work claims match the cited sources
Each related tool SHALL be described only by features documented in the source cited for it, and the source year SHALL be visible in the comparison. Table 1 SHALL include CodeAid. No sentence SHALL claim that all other tools give only verdicts.

#### Scenario: Reader checks CodeRunner
- **WHEN** a reader reads the CodeRunner description and its Table 1 column
- **THEN** it credits author-defined feedback and hidden tests, citing the CodeRunner documentation

### Requirement: Methodology is self-contained
The Methodology SHALL describe the origin of the design principles, the activity context, the sample, the SUS calculation and confidence-interval method, the Likert summaries with distributions, the qualitative coding procedure, and the submission-inspection criterion. Any detail not available in the repo SHALL be marked visibly as pending author input rather than invented.

#### Scenario: Detail missing from the repo
- **WHEN** a methodology detail (e.g., activity duration) is not recorded in the repo
- **THEN** the PDF shows a visible pending marker at that spot and the reply lists it as a question

### Requirement: Evaluation-time features are separated from later ones
The paper SHALL state which features were available at the 2026-10-29 classroom test and which were added afterwards, as determined from git history.

#### Scenario: Reader asks what students used
- **WHEN** a reader reads the implementation or evaluation section
- **THEN** it says that per-test visibility in lessons, the failing-test report on lesson exercises and custom runs came after the test

### Requirement: English and Portuguese versions stay in sync
`main.tex` and `main-ptbr.tex` SHALL keep the same sections, labels, tables, figures, numbers and citations, and both SHALL compile without errors.

#### Scenario: Build both
- **WHEN** both files are compiled with latexmk
- **THEN** both PDFs build without errors or undefined references
