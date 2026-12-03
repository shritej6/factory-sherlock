# Milestone documents

The course documents for CS3320 (Dr. Chibuzo Ukegbu), as submitted on Canvas.

| Document | Submitted | File |
|---|---|---|
| Term Project Proposal | 2026-11-04 | term-project-proposal.pdf |
| Milestone 1 Report (Week 8 proposal and design, Week 9 environment, Week 10 database and queries) | 2026-11-04 | milestone1-report.pdf |
| Milestone 2 Check-in | 2026-11-20 | milestone2-checkin-report.pdf (source: milestone2-checkin-report.md) |
| Final Report | Final submission | final-report.pdf (source: final-report.md; figures in figures/) |

## Building a document from Markdown

`build_documents.py` converts a Markdown file to DOCX and PDF. Run it from `backend/` with the `docs` dependency group (`cd backend && uv run --group docs python ../docs/milestones/build_documents.py`). The PDF is then printed by Chrome from styled HTML (html_pdf.py: Letter pages, running footer with page numbers, embedded figures). Without Playwright the script falls back to LibreOffice when `soffice` works, and otherwise to reportlab, so `python3 docs/milestones/build_documents.py` with python-docx, pypdf, reportlab, and Pillow installed still produces a plain PDF. The builder also accepts a path to any Markdown file outside this directory; Markdown image lines (`![caption](path)`) are embedded as figures.

```
cd docs/milestones
python3 build_documents.py                                # builds every *.md except README.md
python3 build_documents.py milestone2-checkin-report.md
python3 build_documents.py --no-pdf                       # DOCX only
python3 build_documents.py --compact report.md            # denser page layout for length limits
```

The script prints the method used and the PDF page count. Generated files are overwritten on every run.

Mermaid blocks are embedded as figures when a rendered PNG exists in `figures/` (named `<document>-<n>.png`, where n counts the Mermaid blocks in the file). Render them first with `make render-figures`, which runs `scripts/development/render_milestone_figures.py` through Playwright and an installed Chrome, the same way as `make render-diagrams`.
