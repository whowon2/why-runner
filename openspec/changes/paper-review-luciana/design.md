## Context

The paper was reframed in `paper-scientific-rewrite` (PR #126). The reviewer's comments target overclaiming, related-work fairness and missing methodology detail. Repo facts checked for this change:

- **Evaluation-time state.** The survey was answered 08:31–08:41 on 2026-10-29. The first fix PR (#81) merged at 14:13 that day, so the class used `main` up to #80. At that time: lesson exercise pages listed every test's input (hidden included) and expected outputs only when the lesson opted in; a failing lesson submission showed no test report; AI help used the free-form prompt, 10 calls / 10 min per student; the chain was Gemini 3.5 Flash → Flash-Lite → Claude Haiku 5.5 (Haiku only if a key was set). Added later: per-test visibility and the exercise failure report (#83), Haiku-first chain (#81), custom run (#89), pt-BR default (#81).
- **Grading.** Lesson score = `passed_count/total_tests` of the latest submission snapshotted at hand-in. The teacher writes free text and cannot override it. Lesson submissions run every test. A constraint violation keeps `passed_count`, so it is marked as a violation and gives no completion or contest credit, but the lesson score still counts passed tests.
- **AI prompt.** `SYSTEM_INSTRUCTION`: "explain the logic error without giving the exact fix". The model receives the unredacted failing test. The free-form prompt asks it to "explain why the input leads to the expected output", and nothing tells it to keep hidden tests secret.
- **Sources.** CodeHelp/CodeAid papers describe student-supplied code, error and question, with no judge integration. CodeRunner docs (v5.10.6, 2026) describe template graders, custom feedback HTML and hidden tests. DOMjudge config has `show_sample_output` (sample diff) and `show_compile`. run.codes now redirects to a parked domain; the FAPESP 2015 news is the only reachable source. `gemini-3.5-flash` is no longer listed on Google's model page (Flash-Lite is). `claude-haiku-5-5` is on Anthropic's models overview.
- **Survey data in repo.** Aggregates plus partial distributions in `docs/evaluation/survey-review.md`. The raw CSV is not checked in.

## Goals / Non-Goals

**Goals:** answer every review item in text or in the reply table, use only verified facts, and keep EN/pt in sync within the page limit (14 pages).

**Non-Goals:** new data collection (production DB only read, read-only, for class size and timing, at the author's request), changing the ethics wording, editing the banner or deck.

## Decisions

- **Pending marker.** `\pending{...}` (red) marked author-only details during the review; all were resolved with the author and the production DB (read-only) and the macro was removed.
- **CI.** Report a t-based 95% CI from the stored mean/SD (72.1 ± 2.045·18.3/√30 = 65.3–78.9) and a one-sample t-test against 68 (t ≈ 1.23, p ≈ 0.23). This replaces the earlier z-based 65.6–78.6. It says plainly that the mean is not significantly above 68.
- **Likert distributions.** Full per-point counts from the survey CSV export (author's Downloads, not checked in).
- **Table 1.** Add CodeAid and a "source year" header row. Replace "Explanatory (LLM) feedback" with two rows: "Feedback beyond the verdict (test data, diff, author-defined)" and "LLM explanations". Rename "Feedback sees the failing test" to "LLM receives the judge's test result".
- **Models.** Cite the provider model pages (accessed Dec 2026) instead of the 2023 Gemini report.
- **Figure 1.** Crop the existing screenshot to the statement and failing-attempt column (pre-evaluation UI, 2026-10-16). Both language versions use the same image, since the UI is in Portuguese.

## Risks / Trade-offs

- [Page overflow from the added methodology] → tighten wording elsewhere and check the page count after the build.
- [Pending markers left in] → the reply lists each one, and the commit message flags them.
- [Run.codes claims lost] → keep only the FAPESP-backed facts and ask the author whether an accessible source exists.

## Merge with PR #128 (examiner revisions)

Kept #128's Background section, questionnaire parts (a)–(d), instrument-attributed abstract, `flafter`, Table 1 wording ("informed by"), course translation and semicolon contributions, on top of this change's text. To stay at 14 pages: Table 4 (post-test changes) folded into one sentence, Figure 1 set beside its caption, and wording tightened in related work, implementation, validation, discussion, limitations, future work and conclusion. No claim or number changed.
