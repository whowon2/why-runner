# paper-examiner-revisions Specification

## Purpose
Requirements the thesis paper (`overleaf/main.tex`, pt-BR twin `overleaf/main-ptbr.tex`) must keep after the banca examiner review: findings attributed to their instruments, a theoretical foundation, academic wording and float placement, and honest, in-sync, page-limited content.
## Requirements
### Requirement: Findings are attributed to their instruments
The abstract, resumo, introduction and methodology of `overleaf/main.tex` and `overleaf/main-ptbr.tex` SHALL state that the classroom evaluation used a questionnaire with three parts (SUS, activity-specific Likert items, open questions), and the abstract/resumo SHALL attribute each reported finding to the instrument it came from.

#### Scenario: Reader reads the abstract
- **WHEN** a reader reads only the abstract
- **THEN** the usability score is tied to the SUS, and "AI hints valued most" and "exact output matching the main obstacle" are tied to the Likert items and open answers, not the SUS

#### Scenario: Reader reads the methodology
- **WHEN** a reader reads the Methodology's instruments paragraph
- **THEN** it lists the profile items, the aspects covered by the Likert items, and the three open questions, before Table 3 appears in the results

### Requirement: Paper has a theoretical foundation
The paper SHALL include a short background section discussing challenges in teaching introductory programming and usability engineering with its impact on learning, and the introduction SHALL motivate why usability matters for a learning tool.

#### Scenario: Reader asks why usability was measured
- **WHEN** a reader reads the introduction and background
- **THEN** they find a cited argument linking interface usability to learning (e.g., extraneous cognitive load) before the SUS results

### Requirement: Wording and formatting follow academic conventions
Table 1 SHALL use formal row labels; the course name SHALL be translated in the English version; the classroom problems SHALL be described as programming problems solved in Python; the Contributions list SHALL be separated by semicolons; and every figure and table SHALL appear after its first textual mention in both compiled PDFs.

#### Scenario: Float placement check
- **WHEN** both PDFs are compiled
- **THEN** no figure or table appears on a page before the page containing its first `\ref`

### Requirement: Revisions stay honest, in sync, and within limits
Every reference added to `refs.bib` SHALL be verified to exist with correct metadata; every survey item, count and result SHALL come from the paper or repository; both language versions SHALL carry the same content; and both SHALL compile without undefined references in at most 14 pages.

#### Scenario: Build check
- **WHEN** `latexmk -pdf` runs on both files
- **THEN** both compile with no undefined citations or references and are ≤14 pages
