# UK Energy Shock & Monetary Policy — Prize Essay

Private working repository. Economics essay prize (Reis-judged).

**Question:** Following a sharp rise in UK energy prices, how should monetary policy respond?
**Given context:** UK is a net energy importer. Bank of England mandate = 2% inflation.

## Hard rules
- Max **1500 words** in the body. Reference list does not count.
- Harvard in-text citation `(Author, Year)`. In-text cites likely **count** toward the limit — keep lean. (Confirm competition rule before finalising.)
- One anchor figure, maybe one conceptual second. Diagrams/tables do not count.
- Never invent a citation, figure, page number, or statistic. Unverified items are flagged `VERIFY`.

## Word budget (mapped to rubric)
| # | Section | Words | Status |
|---|---------|------|--------|
| 1 | Intro + reframe (thesis) | 170 | final |
| 2 | The shock, defined correctly | 230 | final |
| 3 | Theory: why the tradeoff exists | 300 | final |
| 4 | Evidence: UK 2022 and the 1970s | 280 | final |
| 5 | Strongest counterargument + reply | 260 | final |
| 6 | The recommendation, stated directly | 200 | final |
| 7 | Close | 60 | final |
| | **Total** | **~1500** | **1,404 — FINAL** |

## Repo layout
- [`sections/`](sections/) — **one file per section** (notes + prose draft). This is where each section is developed.
  - `01-intro-reframe.md`, `02-the-shock.md`, `03-theory.md`, `04-evidence.md`, `05-counterargument.md`, `06-recommendation.md` (07 to come)
- [`final-essay.md`](final-essay.md) — the **final** essay text in one place (readable copy; `essay.pdf` is authoritative).
- [`verified-data.md`](verified-data.md) — every statistic and citation with exact source; `VERIFY` flags on anything not yet primary-confirmed.
- [`references.md`](references.md) — the Harvard reference list.

## Build (XeLaTeX)
- `essay.tex` — working file (intentionally no `\end{document}`), `brandstyle.sty` — house style (Poppins headings / Lora body via explicit `.ttf` paths in `fonts/`).
- `body.tex` — running prose only (word count is taken over this file). `figures/fig-energy.tex` (verified ONS anchor bar), `figures/fig-asad.tex` (conceptual supply-shock diagram).
- Compile: `cp essay.tex nb.tex && printf '\n%s\n' '\end{document}' >> nb.tex && xelatex nb.tex` (run twice), then `cp nb.pdf essay.pdf`.
- Output: **`essay.pdf` — 4 pp A4, complete and verified. Body = 1,404 words** (texcount over `body.tex`, in-text cites included, reference list excluded).

## Status — FINAL
- Every in-essay citation verified end to end: ONS (2022a/b/c), OBR (2022), Bank of England (2022, 2023), Blanchard & Galí (2007a, 2007b), Clarida/Galí/Gertler (1999), Woodford (2003), Pill (2022), Reis (2021), Coibion & Gorodnichenko (2015), Mann (2022, 5 Sep), Bernanke/Gertler/Watson (1997), House of Commons Library (2023), Reuters (2022).
- Completeness checked: all 7 sections, both figures, and the full reference list present in the PDF; nothing truncated.
- Not used in the essay (kept in notes only): DUKES net-import figure, Aoki (2001), Hamilton & Herrera (2004).
