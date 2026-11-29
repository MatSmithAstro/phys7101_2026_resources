# Exercise 3 report templates

Two versions of the department's report template, adapted for Exercise 3, with the same sections and
guidance. You don't have to use them, but they are a good place to start. The grey italic text is
guidance: write around it, then remove it.

**The rules:**

- At most **5 pages of main text** (Introduction to Conclusions), including figures and tables. The title
  page (with the abstract) and the references do not count.
- Appendices are allowed, after the references, but they are **not marked**: anything that matters goes in
  the 5 pages.
- 11 pt text, A4 paper, 2.54 cm margins, whatever you write it in. Single or double column are both fine.
- Submit the report as a **PDF**, with your notebook and the GenAI declaration.

## LaTeX (for Overleaf)

On Overleaf: **New Project → Upload Project**, and upload `exercise3_report_latex.zip` (or the files
`exercise3_report.tex`, `exercise3_report.bib`, `LU_Physics_logo.jpg` and `examplefig.pdf`). Then Recompile.
On your own computer: `latexmk -pdf exercise3_report.tex`.

- Turn the guidance off in one go: change `\guidancetrue` to `\guidancefalse` near the top.
- Double column: change `[11pt]` to `[11pt,twocolumn]` on the first line.
- References: the data and the main software are already in `exercise3_report.bib`; add your own and cite
  them with `\citep{key}` or `\citet{key}`. Only works you cite are listed.
- Figures: `plt.savefig("figure1.pdf", bbox_inches="tight")` in your notebook; upload the PDF and change
  `examplefig.pdf` to its name.

## Word

`exercise3_report_template.docx`: replace the placeholder text, delete the grey guidance, and save as
PDF (File → Save As → PDF). For double column: Layout → Columns → Two, from the Introduction onwards. Use the built-in styles (Heading 1, Heading 2, Caption) so the numbering
updates itself. Figures: `plt.savefig("figure1.png", dpi=200, bbox_inches="tight")`, then Insert → Pictures.
