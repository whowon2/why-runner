## ADDED Requirements

### Requirement: Campus-template front matter precedes the article
`overleaf/main.tex` SHALL begin with a capa and a folha de rosto following the IFMG Campus Ouro Branco TCC template (pages 1-2). The capa SHALL show "INSTITUTO FEDERAL DE EDUCAÇÃO, CIÊNCIA E TECNOLOGIA DE MINAS GERAIS (IFMG)", "CAMPUS OURO BRANCO", the author (Juan Israel dos Anjos), the title, and "Ouro Branco" / "2026". The folha de rosto SHALL show author, title, the nature note "Trabalho de Conclusão de Curso apresentado ao Instituto Federal de Minas Gerais – Campus Ouro Branco, como parte dos requisitos exigidos para a conclusão do curso de Sistemas de Informação.", "Orientadora: Suelen Mapa de Paula", and "Ouro Branco" / "2026". Labels SHALL be in Portuguese; the title SHALL be the article's English title. The SBC article header (authors including the orientadora) SHALL stay unchanged.

#### Scenario: Library opens the deposit PDF
- **WHEN** the built `main.pdf` is opened
- **THEN** page 1 is the capa, page 2 the folha de rosto, with the texts above

### Requirement: Ficha catalográfica and ata de defesa slots
The document SHALL reserve, after the folha de rosto, one page for the ficha catalográfica and then the ata de defesa. Each slot SHALL include `overleaf/deposit/ficha-catalografica.pdf` / `overleaf/deposit/ata-defesa.pdf` (all pages) when the file exists, and SHALL otherwise print a single placeholder page saying the document will be inserted.

#### Scenario: Documents not yet received
- **WHEN** neither PDF exists in `overleaf/deposit/`
- **THEN** the build succeeds and pages 3 and 4 are placeholders for the ficha and the ata

#### Scenario: Ficha received
- **WHEN** `overleaf/deposit/ficha-catalografica.pdf` is added and the document rebuilt
- **THEN** the placeholder is replaced by that PDF with no `.tex` edit

### Requirement: ABNT page counting and numbering
Pages SHALL be counted from the folha de rosto (capa not counted). Pre-textual pages (folha de rosto, ficha, ata) SHALL be counted but carry no printed number; from the article's first page on, the page number SHALL be printed in the top-right corner. The article's text layout SHALL otherwise stay unchanged.

#### Scenario: Reading the total de folhas
- **WHEN** the document is built with one-page ficha and ata
- **THEN** the article's first page is numbered 4 and the last page's number is the total de folhas reported to the library

### Requirement: Keywords and copy-safe accents
`main.tex` SHALL load `\usepackage[T1]{fontenc}`. The abstract SHALL be followed by "Keywords: Online judge; Programming education; Automated feedback; Artificial intelligence; Usability." and the resumo by "Palavras-chave: Juiz online; Ensino de programação; Feedback automático; Inteligência artificial; Usabilidade.", in both `main.tex` and `main-ptbr.tex`.

#### Scenario: Copying accented text
- **WHEN** a reader copies "Educação" from the built PDF
- **THEN** the pasted text keeps the accent as one character sequence, not a detached diacritic

### Requirement: Portuguese version stays in sync
`overleaf/main-ptbr.tex` SHALL carry the same front matter, slots, numbering and keywords, using its Portuguese title.

#### Scenario: Both versions built
- **WHEN** `main.tex` and `main-ptbr.tex` are built
- **THEN** both start with capa, folha de rosto, ficha and ata pages and number the article from page 4
