# AFM Paper Draft: Formalizing the Three-Dimensional Sticky Kakeya Theorem in Lean 4

This directory contains the LaTeX source for the prototype manuscript draft prepared in the style of the *Annals of Formalized Mathematics* (AFM).

## Files

- `main.tex` — main LaTeX manuscript (self-contained; compiles with `pdfLaTeX` + `BibTeX`)
- `references.bib` — BibTeX bibliography

## Compiling Locally

```sh
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Overleaf Settings

- **Compiler**: `pdfLaTeX`
- **Main document**: `paper/main.tex` (if imported as part of the full repository) or `main.tex` (if uploaded as a standalone folder/ZIP)
