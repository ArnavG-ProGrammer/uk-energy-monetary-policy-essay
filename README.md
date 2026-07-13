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
| 1 | Intro + reframe (thesis) | 170 | verdict selected (#3); prose pending |
| 2 | The shock, defined correctly | 230 | draft ~213, figures verified |
| 3 | Theory: why the tradeoff exists | 300 | draft ~265, citations verified |
| 4 | Evidence: UK 2022 and the 1970s | 280 | draft ~290, facts verified |
| 5 | Strongest counterargument + reply | 260 | draft ~245, citations verified |
| 6 | The recommendation, stated directly | 200 | draft ~177, figure verified |
| 7 | Close | 60 | pending |
| | **Total** | **~1500** | ~1190 drafted |

## Repo layout
- [`sections/`](sections/) — **one file per section** (notes + prose draft). This is where each section is developed.
  - `01-intro-reframe.md`, `02-the-shock.md`, `03-theory.md`, `04-evidence.md`, `05-counterargument.md`, `06-recommendation.md` (07 to come)
- [`final-essay.md`](final-essay.md) — the assembled body in one place; author's final paragraphs replace the drafts here.
- [`verified-data.md`](verified-data.md) — every statistic and citation with exact source; `VERIFY` flags on anything not yet primary-confirmed.
- [`references.md`](references.md) — the Harvard reference list.

## Build (XeLaTeX)
- `essay.tex` — working file (intentionally no `\end{document}`), `brandstyle.sty` — house style (Poppins headings / Lora body via explicit `.ttf` paths in `fonts/`).
- `body.tex` — running prose only (word count is taken over this file). `figures/fig-energy.tex` (verified ONS anchor bar), `figures/fig-asad.tex` (conceptual supply-shock diagram).
- Compile: `cp essay.tex nb.tex && printf '\n%s\n' '\end{document}' >> nb.tex && xelatex nb.tex` (run twice), then `cp nb.pdf essay.pdf`.
- Output: `essay.pdf` — 4 pp A4. **Body = 1,407 words** (texcount over `body.tex`, in-text cites included, reference list excluded).

## Verified so far
- ONS (2022): CPI +11.1% (12m to Oct 2022); gas +128.9%, electricity +65.7%.
- OBR (2022): largest fall in real household income since records began (1956-57).
- Theory: Blanchard & Galí (2007); Clarida, Galí & Gertler (1999); Woodford (2003); Pill (2022); Reis (2021, 2022).
- Evidence: BoE rate cycle (Dec 2021→5.25% Aug 2023); Sep 2022 vote 5–3–1; Feb 2023 dovish dissent; EPG £2,500 vs Ofgem £3,549; 1970s ~25% (1975); Bernanke, Gertler & Watson (1997); Blanchard & Galí (2007, oil).
- Open: exact DUKES 2022 net-import figure; sterling $1.035 source; exact 1975 measure; Aoki (2001) / Hamilton & Herrera (2004) if used.
