# TQPR10

Change this `README` to fit your own project. Clone it, remove the `.git`
folder, and push it to your own student GitLab.

This repository is organized with separate folders for documents (e.g., the main
thesis work) and one folder with the code. For the thesis, the easiest place to
look is at `docs/article.md` as this is the main article. This is later
converted to LaTeX and compiled for PDF versions. Most of the work will be done
in the Markdown file, however.

The way this works is cursed. It takes `article.md` and compiles it to LaTeX
with `pandoc`, but this doesn't add any styling and the references are wrong. So
the `Makefile` parses the references and fixes them to work properly, then we
essentially take a predefined preamble and ending section and Frankenstein those
together with the compiled LaTeX from your Markdown-file. This is then compiled
(again) to the finished thesis.

Headers are a little bit strange with this. Try playing around with header
levels and see what works for you, we only used headers `#` and `##` for our
project. You should manually number these when needed.

This template is provided as-is, so if it works for you -- great! If it doesn't,
I make no guarantees that I can fix it for you.

Note that the finished thesis needs to have some pages from the 'official' LiU
thesis template. They way I handled that was to compile that separately and copy
the pages into this document, then fix the page size by 'printing' to PDF.
Abstract should in the end be in that portion. You'll figure it out.

See a
[finished thesis that used this template here.](https://liu.diva-portal.org/smash/get/diva2:1972210/FULLTEXT01.pdf)

## Dependencies for compilation

You'll need the following to use this template:

- `pandoc`
- `pandoc-crossref`
- `latex`
- `python3`

## Usage

In `docs/style/preamble.tex`, edit:

- Line 44
- Lines 108-112

Write your thesis in `docs/article.md`. References in BiBTex-style goes into
`docs/style/sample.bib`, I recommend adding the pdfs with the references in
`docs/references` (and maybe a link document for where you found them) so that
you can easily look back at them. Remove the example there and add your own.
Most things can be done in Markdown -- references, images, footnotes, styling --
but some things might have to be written in raw LaTeX -- graphs, equations. Raw
LaTeX works natively here, so write it inline.

Compile with `make` in `docs/`, then `cd` into `style/`. Process here was...
Weird, but try running `xelatex article-final`, `bibtex article-final` then
`xelatex article-final` twice.
