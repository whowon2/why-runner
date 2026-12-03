## Context

The paper (10 pages EN, 11 pt-BR; WSI limit 14) was reframed scientifically in `paper-scientific-rewrite`. Examiner suggestions are optional, but the user asked to address all unless clearly wrong. Data source of truth: the paper's own evaluation section and the survey definition (`web/lib/surveys/forms.ts`, strings in `web/messages/br.json`): profile = course, prior judge experience (never/few/often), language used; lesson-student Likert items (1–5) = joinFind, answerMode, judgeFeedback, aiHints, handIn, confidence, selfStudy; open questions = "O que mais ajudou no WhyRunner?", "O que atrapalhou, faltou ou deveria mudar?", "Comentários livres".

## Goals / Non-Goals

**Goals:** address all nine suggestions in both languages; add ≤~0.75 page; keep every number unchanged.

**Non-Goals:** new data, new analyses, restructuring sections not mentioned by the examiner, changing ethics wording.

## Decisions

- **Background section** placed between Introduction and Related Work as `\section{Background}` / `Fundamentação Teórica`, two paragraphs: (a) challenges in teaching programming — Robins et al. 2003, Medeiros et al. 2019, Watson & Li 2014 failure rates; (b) usability engineering — Nielsen 1993, ISO 9241-11:2018, cognitive load theory (Sweller et al. 1998) as the link to learning, Ardito et al. 2006 for e-learning usability. All verified online (DOI/publisher). Zaharias & Poylymenakou 2009 dropped: metadata not confirmed.
- **Table 1 row**: "Feedback sees the failing test" → "Feedback informed by failing test case" / "Feedback considera o caso de teste reprovado".
- **Course name**: "Computer Technician course (Técnico em Informática) integrated with high school".
- **Float placement**: move `tab:judge-comparison` (if needed) and `fig:workspace`/`fig:sus-bands`/`tab:*` source after their first reference paragraph; use `[t]`/`[ht]` and verify page numbers via the `.aux` (`\newlabel` page) versus first `\ref` page — checked by inspecting the PDF text per page.
- Numbering note: examiner's "Tabela 2 / Figura 2" are the SUS-items table and SUS-bands figure (combined float) in the current build; the fix covers all floats.

## Risks / Trade-offs

- [Page growth] → background kept to two dense paragraphs; still well under 14.
- [Float moved but LaTeX still floats it earlier on same page top] → use `[!b]`/`[h!]` or move source further; verify in PDF.
