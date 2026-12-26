# Fabula Publication Handoff

Prepared: 2026-12-27
Release version: 1.0.0
Repository: https://github.com/HassanNawaz14/Fabula

This folder collects the copy-ready metadata and the human-only steps for the free public release. No preprint or archive has been uploaded yet, and no DOI has been assigned.

## Files and artifacts

| Item | Path | Upload destination | License |
|---|---|---|---|
| Research paper PDF | `docs/paper/main.pdf` | Research Square | CC BY 4.0 |
| Research paper source | `docs/paper/main.tex` and `docs/paper/figures/` | GitHub repository | CC BY 4.0 |
| Technical report PDF | `docs/final_report/main.pdf` | Zenodo report record | CC BY 4.0 |
| Technical report source | `docs/final_report/main.tex` and `docs/final_report/figures/` | GitHub repository | CC BY 4.0 |
| Repository snapshot | GitHub tag `v1.0.0` | GitHub release and Zenodo artifact record | Code Apache-2.0; documentation/data CC BY 4.0 |
| Synthetic skeleton corpus | `data/raw/skeletons.jsonl` | Zenodo artifact files (gitignored) | CC BY 4.0 |
| Skeleton manifest | `data/raw/skeleton_manifest.json` | Zenodo artifact files if not regenerated | CC BY 4.0 |
| SFT dataset (optional) | `data/processed/` if present | Zenodo files | CC BY 4.0 |
| Model manifest | `models/model_manifest.json` | Already in GitHub | Apache-2.0 metadata |
| Model weights | Not in Git | Not archived in this release | Upstream licenses |

The skeleton corpus can be regenerated from the repository with `python data/scripts/collect.py`; include the raw JSONL and manifest in the Zenodo files so the release is self-contained. Do not upload model weights; the manifest records their SHA-256 digests and upstream licenses. `LICENSE` and `NOTICE` govern the repository snapshot.

## 1. Research Square (new paper)

1. Sign in at Research Square with an author account and start a new preprint submission.
2. Upload `docs/paper/main.pdf`. Use the metadata in `research_square_metadata.md` (title, abstract, authors, keywords, corresponding author).
3. Enter the two coauthor email addresses in the submission system; they are not stored in the repository. ORCID links are optional.
4. Declare the license as **CC BY 4.0**, confirm author approval, and review the platform's AI-use disclosure. The manuscript's declarations section already describes the role of AI tools; authors should verify the statement before submission.
5. Submit the preprint. Research Square assigns the DOI; record it in the handoff table below and add it to `CITATION.cff` and the repository citation section after assignment.

## 2. Zenodo technical report record

1. Sign in to Zenodo and create a new **Publication / Report** record.
2. Upload `docs/final_report/main.pdf` (and optionally `docs/final_report/main.tex` as source). Use `zenodo_report.json` as the metadata reference if it validates in the form; otherwise enter the same fields manually.
3. License: **CC BY 4.0**. Access: **Open**. Authors: Hafiz Muhammad Hassan (corresponding), Muhammad Ibrahim, Shanzey Shahid. Version: 1.0.0.
4. Add the GitHub repository URL as a related identifier. Zenodo assigns a report DOI on publication.

## 3. Zenodo artifact/data record and GitHub release

1. Create a GitHub release and tag `v1.0.0` from the approved `main` branch after review. Do not tag from an unmerged work branch. The release notes draft is `github_release_v1.0.0.md`.
2. Build the code snapshot with `git archive --format=zip --prefix=Fabula-1.0.0/ -o Fabula-1.0.0-code.zip v1.0.0`.
3. Create the Zenodo artifact record using `.zenodo.json` at the repository root. Upload the code snapshot, `data/raw/skeletons.jsonl`, and `data/raw/skeleton_manifest.json` (plus `data/processed/` if the staged SFT split is present). Keep the mixed-license note in the description: code is Apache-2.0; paper/data/records are CC BY 4.0; no weights are included.
4. Link the GitHub repository as a related identifier. Zenodo assigns the artifact DOI.
5. Add the artifact DOI to `README.md`, `CITATION.cff`, `docs/paper/main.tex` (Data Availability), and `docs/final_report/main.tex`, then recompile the PDFs. Until these are updated, the manuscripts refer to the Zenodo release without a DOI.

## Human inputs still needed

- [ ] Coauthor email addresses for Research Square and Zenodo author records.
- [ ] Optional ORCID identifiers.
- [ ] Research Square account submission and assigned DOI.
- [ ] Zenodo report submission and assigned DOI.
- [ ] GitHub merge/tag and Zenodo artifact submission and assigned DOI.
- [ ] Insert assigned DOIs and recompile both PDFs.
- [ ] Decide whether to trim the 11-page paper toward the informal 8-10-page target before submission; the current PDF is complete and compiled.

## Pre-submission checks

Run from the repository root before tagging or uploading:

```powershell
python -m pytest
ruff check .
ruff format --check .
python data/scripts/collect.py
```

Compile both LaTeX documents with MiKTeX `pdflatex` twice (run from each document directory):

```powershell
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

`latexmk` is not available on this machine because MiKTeX cannot find Perl. After compiling, remove `.aux`, `.log`, `.out`, `.toc`, and similar build intermediates while keeping the final PDFs. Check `git status` and `git diff --staged` before committing or tagging.

`pyproject.toml` grants an explicit `E501` (line-length) exemption to `evaluation/generation_comparison/fabula_eval.py` and `provenance.py`, which emit long Markdown and console tables. All other Ruff rules apply there; all other project files enforce the 100-column limit.
