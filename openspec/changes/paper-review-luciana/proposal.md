## Why

Reviewer Luciana Lourdes Silva (comments forwarded by the advisor on 2026-12-02) asks that the WSI paper (`overleaf/main.tex`, pt-BR twin `overleaf/main-ptbr.tex`) align its claims with the evidence it presents. The paper promises correctness, test confidentiality and AI behaviour that the evaluation did not show, overstates what related tools lack, and leaves out methodology details a reader needs. Checking the repo also showed that some features the paper describes did not exist yet at the 2026-10-29 classroom test.

## What Changes

- Introduction: drop the generic "content is poor" claim, the unreferenced claim about teachers' difficulties, and "cheap". Narrow the claim that assistants "do not see the failing test" to what the CodeHelp/CodeAid papers describe. Define the gap as integration of hints that see the submission's judge result, teacher organisation and answer modes. State that report filtering protects only reports shown directly to students.
- Related work: limit each tool to its documented features in the source consulted (year shown). Credit CodeRunner's custom feedback and hidden tests, and DOMjudge's sample-output diff. Add CodeAid to Table 1. Replace the Run.codes website citation (the domain is now parked) with a dated source, and drop any claim it cannot back.
- Methodology: say how literature, the author's experience and informal conversations fed the principles; reword "five colleagues confirmed" to "gave indications". Give the activity context, sample, SUS calculation, CI method, Likert distributions, qualitative coding procedure and the submission-inspection criterion, all from repo data. Details missing from the repo are marked visibly in the PDF as pending author input. Translate the course name.
- Design: tie each principle to a gap. P1 explains the automatic score (passed-test fraction of the latest submission at hand-in) and the teacher's role (free-text feedback, no override). P4 words "explain without the fix" as an instruction. P5 corrects the constraint-violation claim. Implementation justifies each architecture change, gives exact model IDs with provider docs, and separates the features available at the evaluation from those added later. Figure 1 is cropped so its text is readable.
- Evaluation and discussion: word the experience–support link as a possibility, translate the Portuguese quotes (originals in footnotes), reword the deaf student's report, and report that the SUS mean is not statistically distinguishable from 68.
- Banner and deck: only flagged for claims the review says to weaken, not edited.

## Capabilities

### New Capabilities
- `paper-evidence-alignment`: the paper's claims stay within the evidence in the repo and the cited sources, its methodology is self-contained, and the features available at the evaluation are kept apart from later ones.

### Modified Capabilities
<!-- none -->

## Impact

- `overleaf/main.tex`, `overleaf/main-ptbr.tex`, `overleaf/refs.bib`, a cropped `overleaf/figures/workspace.png`.
- No application code, schema or judge changes.
