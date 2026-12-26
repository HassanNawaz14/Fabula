# Rule: Documentation Workflow and File Access

## Description
Maintains the separation between human-facing manuscripts and context-efficient Markdown documentation, and enforces the precedence of the project's sources of truth.

## Guidelines
1. **Working context is Markdown**: use `docs/md/DOCUMENTATION.md` for architecture, schemas, and implementation details.
2. **Truth files decide**: for product decisions (scope, features, architecture choices), `docs/features.md` and `docs/FABULA_DEVPLAN_SOURCE.md` are the sole sources of truth; the generated plan lives in `docs/dev_plan/`. On conflict with `README.md`, `DOCUMENTATION.md`, `assets/`, the paper, or the report, the truth files win.
3. **Human-facing manuscripts**: `docs/paper/` (Research Paper) and `docs/final_report/` (Technical Report) are derived deliverables and may be read or edited for proofreading and release updates. `docs/latex/` has been retired; do not reference it.
4. **Release materials**: `docs/publication/` holds submission metadata and human-handoff instructions; `docs/model_cards/` holds model cards. Never invent a DOI or claim an upload occurred.
5. **LaTeX hygiene**: compile with two `pdflatex -interaction=nonstopmode -halt-on-error main.tex` runs from the manuscript directory when needed; remove `.aux`, `.log`, `.out`, `.toc`, `.fls`, `.fdb_latexmk`, and similar intermediates while keeping the final PDFs.
