# Dissertation repo

UCLA PhD dissertation (Nathan Siu, Medical Informatics, 2026), built from the
[UCLA Graduate Division LaTeX template](https://grad.ucla.edu/academics/graduate-study/thesis-and-dissertation-filing-requirements/).
The dissertation lives entirely in `PhD/`. This repo is synced to Overleaf via GitHub.

Primary work: writing/editing chapter content, managing citations, and migrating three
already-published papers from `source_papers/` into chapters.

## Build

```bash
cd PhD && latexmk -pdf main.tex
```

- **Must run from inside `PhD/`.** Every path in `main.tex` (`aux_files/macros`,
  `chap3_ivcm_registration/main`, figure paths) is relative to that directory.
- Engine is **pdfLaTeX + biber** (not BibTeX). `latexmk` detects the `.bcf` and runs
  biber itself, so one `latexmk -pdf` resolves citations — no second pass needed.
- `latexmk -c` cleans aux files. Never hand-edit `.aux`, `.bbl`, `.lof`, or `.toc`.
- `latexmk` caches which bibliography rule to use in `main.fdb_latexmk`. If you ever see
  `Package biblatex Error: File 'main.bbl' not created by biblatex`, that cache is stale
  and latexmk is running BibTeX — full-clean and rebuild:

  ```bash
  cd PhD && latexmk -C && rm -f main.bbl main.bcf main.run.xml main.fdb_latexmk && latexmk -pdf main.tex
  ```
- To iterate on one chapter quickly, add `\includeonly{chap4_invitro_imagej/main}` to
  `main.tex` — but **remove it before committing.** It silently truncates the PDF and
  wipes the ToC/LoF entries for every other chapter.

### Warnings are not optional
An unresolved `\ref` prints `??` and an unresolved `\cite` prints `[?]` in the filed PDF.
After every build:

```bash
grep -niE 'undefined|multiply.defined|LaTeX Warning' PhD/main.log
```

## Overleaf sync

- Overleaf's main document must stay `PhD/main.tex`; compiler pdfLaTeX.
- **Overleaf must run biber.** It normally auto-detects biblatex and does this with no
  setting change (the compiler stays pdfLaTeX). `PhD/main.bbl` is gitignored, so Overleaf
  cannot fall back on a committed one — if biber doesn't run there, every citation
  renders `[?]`. Verify this on the first push after any bibliography-toolchain change;
  if it fails, set Menu → Compiler dependencies to biber explicitly.
- **`git pull` before editing.** Overleaf commits straight to `main`, so editing a stale
  tree produces conflicts in `.tex` files.
- Never commit an unresolved conflict marker inside a `.tex` file — Overleaf fails to
  compile and its error message does not point at the marker.
- `source_papers/` is gitignored and therefore **invisible to Overleaf**. Anything the
  build needs (figures, `.bib`) must live under `PhD/`. A chapter that
  `\includegraphics` from `source_papers/` compiles locally and breaks on Overleaf.
- A local build passing is not proof: local TeX Live and Overleaf's differ. Confirm
  Overleaf compiles from the synced commit.

## Layout

```
PhD/
  main.tex                    thin: documentclass, 4 packages, \include list, bibliography
  aux_files/
    macros.sty                the real preamble (~35 packages, theorem envs, \replace)
    formatting.tex            geometry, fancyhdr, tocdepth, tocloft
    front_matter.tex          orchestrates front matter in UCLA-mandated order
    title.tex copyright.tex abstract.tex committee.tex dedication.tex
    lists.tex acknowledgements.tex vita.tex
    ref.bib                   the single bibliography
  chap<N>_<snake_case>/
    main.tex
    figures/
source_papers/                gitignored; source manuscripts, not part of the build
```

- Adding a chapter means creating `chap<N>_<topic>/main.tex` **and** adding an
  `\include` line to `main.tex`. Chapters are `\include`d (not `\input`), so each gets
  its own `.aux` and starts on a new page.
- Package and macro changes go in `aux_files/macros.sty`. Page geometry, headers, and
  ToC formatting go in `aux_files/formatting.tex`. Keep `main.tex` thin.
- Front matter order in `front_matter.tex` and its spacing (`\doublespacing` body,
  `\singlespacing` ToC, `\onehalfspacing` acknowledgements) are **UCLA filing
  requirements** — don't change them. Unnumbered front-matter sections use the
  `\phantomsection` + `\addcontentsline{toc}{chapter}{...}` idiom.

### `\replace{}` is the TODO marker
`\replace{arg}` (defined in `macros.sty`) renders its argument in red. It is the
template's convention for unfinished text. Use it for anything left to write.

```bash
grep -rn '\\replace{' PhD/          # canonical progress check
```

**The document must contain zero `\replace{}` before filing.**

## Figures

- Live in `PhD/chap<N>_<topic>/figures/`, **copied** (not symlinked) from
  `source_papers/`, which is gitignored.
- Reference with an explicit path relative to `PhD/`:

  ```latex
  \includegraphics[width=0.8\textwidth]{chap4_invitro_imagej/figures/fig2.png}
  ```

- **Do not add `\graphicspath`.** With per-chapter directories and generic filenames
  (`fig2.png` exists in more than one source paper), `\graphicspath` silently resolves
  to whichever directory it lists first — a wrong figure, with no error.
- Size with `\textwidth` fractions, **never `scale=`**. Textwidth here is 6.5 in
  (letter, 1 in margins) against ~3.5 in for an IEEE column and ~4.8 in for LNCS, so
  every `scale=` value inherited from a source paper is wrong.
- Downsample anything over ~2500 px on its long edge (`sips` ships with macOS):

  ```bash
  sips -Z 2500 --out figures/pipeline.png figures/pipeline.png
  ```

- `\listoffigures` and `\listoftables` are emitted from `aux_files/lists.tex`.

### Label conventions
Chapter-scoped prefixes, because three source papers each have a `fig1` and a `tab1`:

| Kind | Pattern | Example |
|---|---|---|
| Chapter | `ch:<topic>` | `ch:invitro_imagej` |
| Figure | `fig:ch<N>-<slug>` | `fig:ch4-pipeline` |
| Subfigure | `fig:ch<N>-<slug>-<a>` | `fig:ch4-panels-a` |
| Table | `tab:ch<N>-<slug>` | `tab:ch6-reader-study` |
| Equation | `eq:ch<N>-<slug>` | `eq:ch4-dice` |
| Section | `sec:ch<N>-<slug>` | `sec:ch3-methods` |

Never hard-type a figure or table number in prose — always `Figure~\ref{...}`.

## Citations

Single bibliography: `PhD/aux_files/ref.bib`, **biblatex + biber**, `style=numeric`
with `sorting=none` (numbered, order of appearance). Declared in `main.tex`:

```latex
\usepackage{csquotes}
\usepackage[backend=biber,style=numeric,sorting=none,giveninits=true,maxbibnames=99]{biblatex}
\addbibresource{aux_files/ref.bib}
```

- Cite with `\cite{}`. biblatex also offers `\parencite`, `\textcite`, `\autocite`, and
  `\cite[p.~7]{key}` for locators. `natbib`'s `\citep`/`\citet` are **not** available —
  the compatibility option is deliberately off, so don't reach for them.
- The list is emitted by a single `\printbibliography[heading=bibintoc,...]` at the end
  of `main.tex`. That one command produces both the chapter heading and its ToC entry.
  **Never pair it with a manual `\chapter*{Bibliography}` or `\addcontentsline`** — that
  produces two "Bibliography" pages, the first one empty, with the ToC pointing at the
  empty one. This exact bug was in the repo and has been fixed.
- To change how references look, change `style=` only — `ieee`, `nature`, `science`,
  `apa`, `authoryear`, and `numeric-comp` are all installed. No `.bst` editing.
- `maxbibnames=99` is deliberate: it prevents "et al." truncation in the reference list.

- **Zotero is the source of truth.** Add references by exporting BibTeX from Zotero
  rather than hand-typing them. Zotero needs its local API on (Settings → Advanced →
  "Allow other applications on this computer to communicate with Zotero"). Note that
  the local API is **read-only**: adding items needs `ZOTERO_API_KEY` +
  `ZOTERO_LIBRARY_ID` configured on the MCP server.
- **When a reference isn't in Zotero, resolve it against CrossRef, not by hand.**
  `https://api.crossref.org/works?query.bibliographic=<title>&query.author=<surname>`
  for lookup, `https://api.crossref.org/works/<doi>` to confirm a specific DOI. This is
  the same metadata Zotero's add-by-DOI would fetch. Hand transcription has produced
  real errors here — wrong given names, invented page ranges, and a "corrected" title
  that was actually the journal's own typo.
- Mark anything you could not verify with a `% UNVERIFIED:` comment above the entry
  saying why, so it can be checked before filing. Pre-DOI-era works and older
  non-indexed journals legitimately have no CrossRef record.
- Keep Zotero's `author_firstword_year` key style: `deng_global_2019`,
  `stringer_cellpose_2021`, `abramoff_image_2004`.
- **Check for duplicates before adding.** The three source papers share roughly seven
  references under different keys — grep `ref.bib` for the DOI and the first author
  first. Known overlaps: Deng global consensus, Abràmoff ImageJ, Bradley adaptive
  thresholding, Fiji/Schindelin, Aravena, Chan.
- Trim Zotero's `abstract`, `keywords`, `copyright`, `language`, and `urldate` fields on
  export. Keep `doi` and `url`.
- Zotero's plain **BibTeX** export is still fine — biblatex reads `journal`/`year` through
  its compatibility layer, and all 48 current entries came in that way. Zotero's
  **BibLaTeX** export (native `journaltitle`/`date`) is also accepted. Don't mix
  conventions within a single entry.
- Never leave a hand-formatted reference list or an inline `thebibliography` in a
  chapter.

### Papers already in this dissertation are cross-references, not citations
Chapter 6's source paper cites chapters 4 and 3 as `siu_automatic_2021` and
`siu_automated_2026`. Those become `Chapter~\ref{ch:invitro_imagej}` and
`Chapter~\ref{ch:ivcm_registration}`, and the bib entries are dropped.

## Migrating a published paper into a chapter

`source_papers/` → chapter mapping:

| Source | Format | Target chapter |
|---|---|---|
| `1_IVCM_Registration_AMIA` | Word `.docx`, ~5.9k words | `chap3_ivcm_registration` |
| `2_InVitroImageJ_IEEE` | `IEEEtran` conference | `chap4_invitro_imagej` |
| `3_InVitroCellpose_OMIA` | `llncs` / MICCAI (anonymized) | `chap6_invitro_cellpose` |

Chapter 7 (p63 Cellpose) has no source paper yet.

**Strip:**
- `\documentclass` and all `\usepackage` lines — the dissertation preamble governs.
  Add any genuinely new package to `macros.sty`, not to the chapter.
- Vendored `.cls`/`.bst` files (`IEEEtran.cls`, `llncs.cls`, `splncs04.bst`). Never copy
  these into `PhD/`.
- Venue macros: `\IEEEauthorblockN/A`, `IEEEkeywords`, `\titlerunning`,
  `\authorrunning`, `\institute`, `\inst`, `\orcidID`, `\keywords`, `credits`,
  `\ackname`, `\discintname`.
- `\title`, `\author`, `\maketitle`, the `abstract` environment, keyword lists. A chapter
  gets `\chapter{...}` + `\label{ch:...}` and no abstract.

**Convert:**
- `figure*` → `figure` (this document is one-column; `figure*` is meaningless).
- `\subfloat` (from `subfig`) → `subcaption`'s `subfigure` environment. Do not load
  `subfig` or `subfigure`; they conflict with `subcaption`.
- `\section*{Conclusion}` → numbered `\section{Conclusion}`. Starred sections don't
  appear in the ToC.
- Nested in-cell `\begin{tabular}` line-break hacks → `\makecell`.
- Author acknowledgements and funding statements move to
  `aux_files/acknowledgements.tex`, not into the chapter.
- Relabel everything to the chapter-scoped scheme above, and rewrite every hard-typed
  "Figure 3" in prose as `Figure~\ref{...}`.

**Page-limit hacks to reverse.** Conference submissions carry tricks that are wrong in a
dissertation, e.g. chapter 6's source has `\renewcommand{\url}[1]{}`, which silently
deletes every URL in the bibliography. Look for these.

**Anonymization to reverse.** Chapter 6's source is an anonymized MICCAI submission:
real authors are in a `\begin{comment}` block, the funding/COI text is commented out, and
the IRB number reads `[Anonymized]`.

## Template gotchas

- Never load `cite`, `natbib`, or `bibtex`-era style packages — all three conflict with
  `biblatex`. `cite` was removed from `macros.sty` for this reason; don't reintroduce it.
- `biblatex` must be loaded **after** `hyperref`. `hyperref` comes from `macros.sty`
  (line 24), which `main.tex` pulls in before the `biblatex` line, so the current order
  is correct — preserve it if you reshuffle the preamble.
- `subcaption` was commented out in `macros.sty` and is now enabled.
- `algorithm`/`algorithmic` are loaded but unused. `algorithmic` is deprecated — if you
  need pseudocode, switch to `algpseudocode` in `macros.sty`.
- `PhD/main.pdf` is tracked in git, so every local rebuild shows up in `git status`.
  Expected; leave it or commit it deliberately.
- 47 of the 48 entries in `ref.bib` are currently cited. With `sorting=none`, an entry is
  numbered only when first cited, so adding a citation renumbers everything after it —
  never quote a reference number in prose.
