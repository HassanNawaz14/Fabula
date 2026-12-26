# Project Memory & Agent Operational Rules

## 1. Documentation Architecture & Sources of Truth
- **Sole sources of truth**: `docs/features.md` (product & feature specification) and `docs/FABULA_DEVPLAN_SOURCE.md` (dev-plan source brief). The development plan in `docs/dev_plan/` is generated from them and is up to date.
- **Synced documents** (derived, never authoritative for product decisions): `README.md`, `docs/md/DOCUMENTATION.md`, `docs/paper/`, `docs/final_report/`, `docs/publication/`, `docs/model_cards/`, and the diagrams in `assets/`. When a product question arises, consult the truth files first; on conflict, **the truth files win**.
- `docs/md/`: Markdown documentation (`DOCUMENTATION.md`) — designed for AI models, IDE previews, and fast contextual reading.
- `docs/paper/` and `docs/final_report/`: human-facing Research Paper and Technical Report (`main.tex`, `main.pdf`, figures), derived from the implementation and evaluation results.
- `docs/publication/`: submission metadata, handoff checklists, and publication records. `docs/model_cards/`: model cards for the 1B fast route and 3B staged baseline.
- `docs/latex/` was retired after the paper and report were rebuilt in `docs/paper/` and `docs/final_report/`; do not recreate or reference it.

---

## 2. Document Access & LaTeX Build Hygiene
- **Working context**: read `docs/md/DOCUMENTATION.md` for architecture and implementation details; consult `docs/features.md` / `docs/FABULA_DEVPLAN_SOURCE.md` for product decisions.
- **Author-facing manuscripts**: `docs/paper/main.tex` and `docs/final_report/main.tex` may be read and edited when proofreading or updating the paper/report. Keep claims traceable to repository evidence and correct errors before uploading.
- **Compilation**: MiKTeX `latexmk` is unavailable here because it cannot find Perl. Compile from each manuscript directory with `pdflatex -interaction=nonstopmode -halt-on-error main.tex` twice. Remove `.aux`, `.log`, `.out`, `.toc`, `.fls`, `.fdb_latexmk`, and similar intermediates afterwards; keep the final PDFs.
- **Human-only release actions**: Research Square and Zenodo uploads, account acceptance, DOI issuance, and publication decisions require the user. Never invent a DOI or claim a submission occurred.

---

## 3. General Project Context
- **System**: **Fabula** — a small, single-player Python mystery game (kind-of-open world): **5–6 NPCs**, **3–4 named locations**, ~**4–6 clues**, **~10-minute** session; v1 mystery types **theft, disappearance, murder** (solution shape: who / how / why).
- **Two phases [DECIDED]**:
  - *Generation (before play, local)*: **two fine-tuned generation routes** evaluated and compared. The **fast route** fine-tunes Llama-3.2-1B (QLoRA, Unsloth, Kaggle T4) on 1,200 compiler-verified Compact Blueprint DSL samples from the deterministic Python generator; at runtime it emits the compact DSL and the **deterministic compiler** expands it into a validated bundle and proves candidate-elimination solvability. The **staged baseline** fine-tunes Qwen2.5-3B on 2,558 teacher-distilled staged JSON pairs (teacher: `Qwen2.5-7B-Instruct`, Apache-2.0) and emits `world.json`, `truth.json`, `clues.json`, and `npcs/<id>/identity.json` + `memory.json` through schema-checked stages. The 1B blueprint is **not** teacher-output distillation. Both produce validated JSON bundles; the 1B case is not merely raw LLM JSON.
  - *Play (~10 min)*: the Python engine builds the world from JSON; neither fine-tuned model runs during play, and NPC conversation uses **live APIs** when a key is configured, with a deterministic authored **scripted fallback** when no key is available (no Ollama/local chat model in either path).
- **Hybrid AI Architecture**:
  - *The Body (classical AI)*: simplified NPC schedules + shortest-path routing, perception, engine rules, journal/timer/accusation — a headless pure-Python core with **zero UI imports** (thin Pygame/Arcade UI on top, engine choice open).
  - *The Voice (live API + scripted fallback)*: prompt assembler builds each NPC's prompt **only** from that NPC's `identity.json`, `memory.json`, and chat history; Gemini/xAI provider abstraction (≥2 providers), ≈2–3 s latency, per-session token cap, canned fallback lines. With no key, a deterministic authored scripted responder keeps play possible and reveals eligible NPC clues; it is excluded from live-provider metrics.
- **Spoiler firewall [DECIDED]**: `truth.json` is engine-only and must never enter any prompt or API call; per-NPC isolation is **enforced by tests**, not prompt wording. Only culprit(s) hold the true account; lies are authored `cover_story`s.
- **Evaluation [DECIDED]**: the NPC behavioural programme targets secret-keeping, knowledge boundary, persona adherence, consistency, culprit-lie consistency, disclosure adherence, and provider robustness via probe suites and a base-vs-fine-tune experiment. The published generation comparison separately measures validity, solvability, CPU latency, provenance, and a small four-case rubric; do not present that rubric as population evidence of narrative quality.
- **Licensing and release facts**: code is Apache-2.0; paper, report, synthetic data, evaluation records, and original diagrams are CC BY 4.0; model weights are not in Git and retain upstream terms (Qwen2.5 Apache-2.0; Llama 3.2 Community License). `LICENSE`, `NOTICE`, `CITATION.cff`, `.zenodo.json`, and `models/model_manifest.json` record this. No Zenodo or Research Square DOI exists until the human submits; do not claim otherwise.
- **Explicitly not in MVP**: GA planner, MLP action classifier, K-Means clustering (HG-10 default: skip), generated art, scraping, runtime local chat.
- **Repository Cleanliness**:
  - Root contains `README.md`, `AGENTS.md`, `LICENSE`, `NOTICE`, `CITATION.cff`, `.zenodo.json`, `.gitignore`, `.agents/`, `assets/`, `bundles/`, `data/`, `docs/`, `evaluation/`, `models/`, `src/`, `tests/`, and `training/`.
  - 17 curated bundles under `bundles/library/` are tracked and validated; the generated synthetic corpus under `data/raw/` is gitignored, regenerable with `python data/scripts/collect.py`, and belongs in the Zenodo artifact files. Model weights and `.gguf` files are never committed; `models/model_manifest.json` records SHA-256 digests.
  - `assets/` holds the three current diagram pairs (`system_architecture`, `decision_engine_dispatch`, `town_knowledge_diffusion`) in SVG + 2× PNG; PNGs are regenerated from the SVGs (headless Chrome at 2× scale).
  - LaTeX build intermediates (`*.aux`, `*.log`, `*.out`, `*.toc`, `*.fls`, `*.fdb_latexmk`) must always be removed after compiling; keep the final `main.pdf` deliverables.

---

## 4. Git Workflow: One Work Package (WP) per Branch

These rules are mandatory for every coding agent and contributor.

- **`main` is integration-only.** Never commit, merge, or push directly to `main`. Every change reaches `main` through a pull request (PR).
- **One WP-X per branch.** A WP corresponds to a dev-plan workstream/task package (WP-A, WP-B, …, WP-J). Create each branch from the latest `origin/main` and name it `wp-<letter>-<short-slug>` (e.g. `wp-e-local-generation`, `wp-f-simulation-core`). A branch must contain only that WP's work; do not mix unrelated WPs or chores into it. Tests and docs that belong to the WP stay in the same branch.
- **Open the PR only when the WP is complete.** Merge a WP branch only after every task in that WP is implemented and the quality gates pass. Do not open a PR for an incomplete WP unless the user explicitly asks for a draft/early PR.
- **Follow-up changes after a WP merges.** Do not resume or force-push the merged branch. Branch again from the updated `origin/main` with a descriptive name (`wp-e-02-local-runner`, `fix/wp-e-bundle-swap`, …) and open a new PR.
- **PRs are required for every merge.** Use `gh pr create --base main`; never merge locally. The PR title must identify the WP (e.g. `[WP-E] Local generation runtime`), and the description must list completed tasks, tests run, and known gaps.
- **Pre-PR quality gates:** `python -m pytest`, `ruff check .`, `ruff format --check .` must pass. Never commit secrets, API keys, datasets, model weights, or build artifacts.
- **Curated case bundles are the one exception to "no generated bundles".** Validated cases under `bundles/library/<case_id>/` may be committed as ready-to-play content, but only for a curated set in which `validate_case` passes for every case. The `bundles/` ignore rule stays in place so routine generation runs never add new cases automatically.
- **History is shared:** never force-push a published branch, never rewrite `main`, and never merge a WP branch into `main` without a PR. Agents must not commit, push, or open PRs unless the user requests it or the request is the documented WP-completion flow.
