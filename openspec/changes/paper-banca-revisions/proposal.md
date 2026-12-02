## Why

Banca examiner Ângelo Magno de Jesus (IFMG) reviewed the thesis paper (`overleaf/main.tex`, pt-BR twin `overleaf/main-ptbr.tex`) and made nine optional suggestions. The most substantive: the abstract attributes "AI hints were valued most" and "exact output matching was the main obstacle" to no instrument (readers infer the SUS, which cannot yield those findings); the Likert questionnaire is barely described in the Methodology; and the paper stresses usability without grounding why usability matters for learning, nor any theoretical foundation on the challenges of teaching programming.

## What Changes

- Abstract/resumo name the instruments behind each finding: SUS for usability, Likert items and open-question thematic analysis for the valued feature and the main obstacle.
- Introduction mentions the three-part questionnaire (SUS, Likert items, open questions) and motivates usability's impact on learning.
- Methodology lists what the questionnaire covers: profile items, the seven activity-specific Likert aspects, and the three open questions (wording from `web/lib/surveys/forms.ts` / `web/messages/br.json`).
- New short "Background" section (challenges in teaching programming; usability engineering and its impact on learning) with verified references added to `overleaf/refs.bib`.
- Table 1 row "Feedback sees the failing test" reworded to formal terminology.
- "Técnico em Informática" given an English translation; "two Python problems" → programming problems to be solved in Python.
- Table 2 and Figure 2 (and any other float) placed after their first mention.
- Contributions enumeration separated by semicolons.

## Capabilities

### New Capabilities
- `paper-examiner-revisions`: requirements the thesis paper must meet after the banca examiner's review (instrument attribution, questionnaire description, theoretical foundation, wording, float placement, EN/pt-BR parity, page limit, honest data and citations).

### Modified Capabilities

## Impact

`overleaf/main.tex`, `overleaf/main-ptbr.tex`, `overleaf/refs.bib`. No application code. Page limit ≤14 pages (WSI) must still hold.
