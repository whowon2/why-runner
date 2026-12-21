## 1. Shared front matter

- [x] 1.1 Create `overleaf/tcc-front-matter.tex` with `\tccfrontmatter{title}`: capa, folha de rosto, ficha slot, ata slot, page counter reset, `tccnumbered` page style
- [x] 1.2 Create `overleaf/deposit/` with a README naming the expected PDF files

## 2. main.tex

- [x] 2.1 Add `\usepackage[T1]{fontenc}` and `pdfpages`; input the front-matter file
- [x] 2.2 Call `\tccfrontmatter` before `\maketitle`; switch to numbered pages from the article's first page
- [x] 2.3 Add Keywords under the abstract and Palavras-chave under the resumo

## 3. main-ptbr.tex

- [x] 3.1 Mirror front matter (Portuguese title), numbering and keywords

## 4. Verify

- [x] 4.1 Build both with latexmk; check page order, placeholders, numbers start at 4, article layout unchanged (same article page count)
- [x] 4.2 Test slot swap with a dummy PDF in `deposit/` then remove it
- [x] 4.3 Report total de folhas
