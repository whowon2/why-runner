## Why

The TCC deposit at IFMG Campus Ouro Branco (RI-IFMG) and the library's ficha catalográfica request both require the FINAL TCC as one PDF that follows the campus template: capa, folha de rosto, ficha catalográfica (verso of the folha de rosto) and ata de defesa before the text. The official deposit version is the English article `overleaf/main.tex`, which today is only the 14-page SBC article: no front matter, no page numbers (so no "total de folhas" to report), no keywords, and no `T1` font encoding (accented text copied from the PDF breaks).

## What Changes

- Add a campus-template front matter before the article in `overleaf/main.tex`: capa and folha de rosto with Portuguese labels (institution, nature note, Orientadora, Ouro Branco, 2026) and the English title.
- Add a ficha catalográfica slot (page after the folha de rosto) and an ata de defesa slot (after the ficha). Each slot includes a PDF from a fixed path when the file exists, else prints a placeholder page, so swapping in the real documents is dropping a file and rebuilding.
- Add ABNT page numbering: pages counted from the folha de rosto (capa uncounted), pre-textual pages unnumbered, numbers printed top-right from the article's first page. The article's text layout is otherwise unchanged.
- Add `\usepackage[T1]{fontenc}` to `main.tex`.
- Add `Keywords:` under the abstract and `Palavras-chave:` under the resumo (5 terms each, semicolon-separated).
- Mirror keywords, front matter (Portuguese title) and page numbering into `overleaf/main-ptbr.tex`.

## Capabilities

### New Capabilities
- `tcc-deposit-front-matter`: the thesis PDFs carry the IFMG Ouro Branco pre-textual elements (capa, folha de rosto, ficha and ata slots), ABNT page counting/numbering, keywords, and copy-safe accents.

### Modified Capabilities

## Impact

- `overleaf/main.tex`, `overleaf/main-ptbr.tex`; new shared `overleaf/tcc-front-matter.tex`; new folder `overleaf/deposit/` for the ficha/ata PDFs once received.
- No app code (web/judge) touched.
