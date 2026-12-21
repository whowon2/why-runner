## Context

`overleaf/main.tex` uses `sbc-template.sty`, which sets `\pagestyle{empty}` and forces `\thispagestyle{empty}` in `\maketitle`; the PDF has 14 unnumbered pages. The campus template (Word, ABNT NBR 14724) orders the pre-textual part as capa, folha de rosto, ficha catalográfica (verso of rosto), ata/folha de aprovação, then optional elements; its page counting starts at the folha de rosto (template PDF page 16 prints 15), numbers shown only from the first textual page, top-right. The deposit guide says the ficha (from the library) and the signed ata (from the orientadora) are inserted into the TCC file before deposit.

## Goals / Non-Goals

**Goals:** single PDF ready for the ficha request now and for deposit after the two documents arrive; swapping them in needs no `.tex` edit; a well-defined "total de folhas".

**Non-Goals:** reformatting the article to ABNT body style (fonts, 1.5 spacing, margins) — the work is deposited as an SBC-format Artigo; optional dedicatória/agradecimentos/epígrafe; sumário/lists.

## Decisions

- **Shared `overleaf/tcc-front-matter.tex`** defining `\tccfrontmatter{<title>}` used by both `main.tex` and `main-ptbr.tex`, so the two stay in sync and only the title differs. Alternative: duplicate blocks in each file — rejected (drift).
- **Slots via `\IfFileExists` + `pdfpages`** (`\includepdf[pages=-,pagecommand={\thispagestyle{empty}}]`), fixed paths `overleaf/deposit/ficha-catalografica.pdf` and `overleaf/deposit/ata-defesa.pdf`. pdfpages advances the page counter per included page, so a multi-page ata keeps numbering correct.
- **Page numbering by a local page style** `tccnumbered` (number in the header, right-aligned, empty footer) set after `\maketitle`, plus `\thispagestyle{tccnumbered}` to override the SBC first-page `empty`. The header already exists in the article class geometry, so the text block does not move. Counter set to 1 at the folha de rosto; capa uses page counter 0 and is unnumbered. Alternative: fancyhdr — rejected as unneeded dependency.
- **Front-matter pages reuse the SBC text block** (centered, `\vfill`-spaced) instead of switching margins with geometry, which would interfere with the SBC layout.
- **Language**: Portuguese labels (campus template), English title (work's language) — decided by the user.
- **`deposit/` PDFs are not committed by this change**; when received the user drops them in and rebuilds (committing them is the user's call; the ata carries signatures).

## Risks / Trade-offs

- [Ata has more than one page] → pdfpages counts each page; total de folhas changes, re-read it after inserting.
- [Library counts folhas differently, e.g. including capa] → report the rule used (template: count from folha de rosto) and the PDF page count, so the user can adjust.
- [T1 fontenc changes glyph metrics slightly, may reflow the article] → rebuild and check page count/figures.
- [Keywords make the SBC first page overflow: page 1 was already full with abstract + resumo] → accepted: "Palavras-chave" lands at the top of the article's second page and the text after it shifts; `main.tex` keeps 14 article pages, `main-ptbr.tex` grows by one page (last two references). Fitting both on page 1 would mean shrinking the SBC header spacing, which this change keeps unchanged.
