# Fabula v1.0.0 — Public Research Artifact

Fabula is a two-tier neurosymbolic mystery-generation pipeline. A fine-tuned 1B Llama-3.2 model emits a compact blueprint sketch; a deterministic compiler expands it into a schema-valid mystery bundle and proves solvability. A fine-tuned 3B Qwen2.5 staged-JSON route is included as the measured baseline.

## Highlights

- 44/44 included fast-route runs produced schema-valid, solvability-proved bundles.
- Warm fast-route generation averaged 9.03 s on the recorded CPU environment; the staged baseline averaged 657.7 s across two valid runs and failed final validation in one of three cold attempts.
- 17 validated ready-to-play case bundles, deterministic synthetic-data generators, evaluation records, and provenance analysis.
- Research paper: *Neural Sketches, Symbolic Proofs: A Two-Tier Neurosymbolic Pipeline for Fast, Solvable AI-Generated Mysteries* (Research Square preprint).
- Technical report: *Fabula: A Neurosymbolic Engine for AI-Generated Mystery Games* (Zenodo).

## Included

- Source code under `src/`, tests under `tests/`, and training/evaluation scripts under `training/` and `evaluation/`.
- Curated case bundles under `bundles/library/` and the model manifest with SHA-256 digests under `models/`.
- Synthetic skeleton generation and cleaning scripts under `data/`; the generated 300-scenario corpus and manifest are attached to the Zenodo artifact record and can be regenerated with `python data/scripts/collect.py`.
- Launch manuscripts, figures, and publication handoff notes.

Model weights are **not** included. Base and fine-tuned models remain subject to the upstream Qwen2.5 (Apache-2.0) and Llama 3.2 Community License terms.

## Licenses

- Code: Apache License 2.0 (`LICENSE`).
- Paper, technical report, synthetic data, evaluation records, and original diagrams: CC BY 4.0.
- Model artifacts and upstream notices: see `NOTICE` and `models/model_manifest.json`.

## Reproduce

```bash
python -m pytest
ruff check .
ruff format --check .
python data/scripts/collect.py
```

Compile the paper and report with two `pdflatex -interaction=nonstopmode -halt-on-error main.tex` passes from each manuscript directory. Remove intermediate LaTeX build files after compiling.

## Citation and archive DOI

The Zenodo artifact DOI is pending deposit and should be added here and in `CITATION.cff` once assigned. Until then, cite `CITATION.cff` and link to this repository and its `v1.0.0` tag.

**Full Changelog**: https://github.com/HassanNawaz14/Fabula/commits/v1.0.0
