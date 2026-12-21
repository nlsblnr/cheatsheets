# Cheat sheet template for LaTeX

A template for dense exam cheat sheets: A4 landscape, five columns, coloured heading bars, as
little white space as possible. It grew out of my own cheat sheet for Visual Computing at ETH Zürich.

The compiled example, [`cheatsheet.pdf`](cheatsheet.pdf), is its own manual: every section shows
one feature, and its source in `sections/` shows how it's done. Replace the content with yours and
keep the layout.

## Quick start with Overleaf

[Overleaf](https://www.overleaf.com) is a free online LaTeX editor, so you don't need to install anything.

1. Download the template as a ZIP from [adelgavranovic.ch/cheatsheet](https://adelgavranovic.ch/cheatsheet).
2. On Overleaf, choose **New Project → Upload Project** and select the ZIP. (Safari unzips downloads
   by itself; if it did, right-click the folder and choose **Compress** to get a ZIP again.)
3. Press **Recompile**. If Overleaf compiles a different file, set **Menu → Main document** to
   `cheatsheet.tex`.

## Building locally

With a TeX distribution (TeX Live, MacTeX or MiKTeX):

```sh
latexmk -pdf cheatsheet.tex
```

No `-shell-escape` and no Python needed. Every package used is part of a standard TeX Live installation.

## Files

| File | Purpose |
| --- | --- |
| `cheatsheet.tex` | Puts the sheet together: one `\input` line per section. |
| `sections/` | The content, one file per topic. |
| `src/header.tex` | The layout: page, font, columns, lists, heading bars. |
| `src/newcommands.tex` | Helpers (`\colpic`, the `kasten` box) and your own shortcuts. |
| `images/` | Your pictures, e.g. cropped screenshots of lecture slides. |

## How to use it

- **Add a topic:** create `sections/Topic_Name.tex`, starting with the line
  `% !TEX root = ../cheatsheet.tex`, and add `\input{sections/Topic_Name.tex}` to `cheatsheet.tex`.
  Reorder the sheet by moving those lines. Overleaf's file system is case-sensitive, so the name in
  `\input` has to match the file name exactly, capitals included.
- **Headings:** `\section` makes a red bar, `\subsection` a dark gray one, `\subsubsection` a light
  gray one. `\paragraph{Term}` is a run-in, underlined heading.
- **Columns:** the content sits inside `\begin{multicols*}{5} ... \end{multicols*}` in
  `cheatsheet.tex`. Change the number for more or fewer columns. `\newcolumn` jumps to the next one.
- **Pictures:** put `foo.png` into `images/` and write `\colpic[0.9]{foo}`. The number is the
  fraction of the column width; without it the picture gets half.
- **Boxes:** `\begin{kasten}{Title} ... \end{kasten}` for what you must not miss.
- **Code:** `\begin{lstlisting}[language=Python] ... \end{lstlisting}`. Pseudocode goes in
  `\begin{algorithmic}[1] ... \end{algorithmic}`.
- **Formula tables:** the column types `L`, `C` and `R` are `l`, `c` and `r` in math mode, so in
  `\begin{tabular}{R L}` you don't need `$...$` in every cell.
- **Shortcuts:** `\R`, `\mat{A}`, `\bm{a \\ b}`, `\dd x` and more are in `src/newcommands.tex`. Add
  your own at the bottom.
- **Sharing your sheet:** uncomment the `Disclaimer` line in `cheatsheet.tex` for a cover page, and
  fill in your name.
- **Margins:** 5 mm, which nearly every printer handles. You can narrow them in `src/header.tex`,
  but most printers can't print the outer ~4 mm, so do a test print first.
- **US Letter:** replace `a4paper` with `letterpaper` in `src/header.tex`.
- **Writing in German:** replace `english` with `ngerman` in the `babel` line of `src/header.tex`.

## License

[MIT-0](LICENSE) (MIT No Attribution): use it, change it, share it, sell it. You don't have to
mention where it came from.
