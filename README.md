# Fabula: Neurosymbolic Generation of Playable Mystery Games

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![Code License](https://img.shields.io/badge/Code-Apache%202.0-blue.svg)](LICENSE)
[![Data License](https://img.shields.io/badge/Data%20%26%20Docs-CC%20BY%204.0-lightgrey.svg)](NOTICE)
[![Generation](https://img.shields.io/badge/Generation-1B%20Blueprint%20%2B%20Compiler-orange.svg)]()
[![Runtime Voice](https://img.shields.io/badge/Voice-Live%20API%20or%20Scripted-pink.svg)]()
[![Session Scale](https://img.shields.io/badge/Scale-5%E2%80%936%20NPCs%20%C2%B7%20~10%20min-green.svg)]()

> A small, single-player **Python mystery game**. A fine-tuned 1B Llama-3.2 model writes a compact blueprint before play; a deterministic compiler expands it into a validated, solvability-proved bundle. During play, a headless engine drives NPC schedules and perception, and NPC conversation uses live APIs with a deterministic **scripted fallback** when no key is configured.

---

## 📖 Full Technical Documentation
For the complete technical breakdown including architecture, schemas, prompts, evaluation metrics, and the implementation plan:

- 📄 **Markdown Technical Docs (for AI / Reading)**: **[docs/md/DOCUMENTATION.md](docs/md/DOCUMENTATION.md)**
- 📝 **Research Paper**: **[docs/paper/main.pdf](docs/paper/main.pdf)** · source: [docs/paper/main.tex](docs/paper/main.tex)
- 📕 **Technical Report**: **[docs/final_report/main.pdf](docs/final_report/main.pdf)** · source: [docs/final_report/main.tex](docs/final_report/main.tex)
- 📦 **Publication Handoff & Artifact Metadata**: **[docs/publication/PUBLICATION_HANDOFF.md](docs/publication/PUBLICATION_HANDOFF.md)**
- 🧭 **Product Specification (single source of truth)**: **[docs/features.md](docs/features.md)** · **[docs/FABULA_DEVPLAN_SOURCE.md](docs/FABULA_DEVPLAN_SOURCE.md)**
- 🗂️ **Development Plan (generated)**: **[docs/dev_plan/](docs/dev_plan/)**
- 💬 **Runtime Conversation Guide**: **[docs/conversation.md](docs/conversation.md)**
- 🧠 **Local Generation Guide**: **[docs/local-generation.md](docs/local-generation.md)**

> **Documentation status:** `docs/features.md` and `docs/FABULA_DEVPLAN_SOURCE.md` are the sole product sources of truth; working documentation is synced to them. The author-facing Research Paper and Technical Report are derived from the project results and are in `docs/paper/` and `docs/final_report/`. Release metadata, licenses, and human submission steps are in `docs/publication/`.

---

## 🏛️ System Architecture
The game runs in two phases — **generation** (local, before play) and **play** (~10 minutes):

- **Phase 1**: player settings (`mystery_type`, `tone`, `difficulty`) → a fine-tuned generation model produces the bundle. The primary fast route uses the 1B blueprint model + deterministic compiler; the staged baseline uses the 3B model with JSON decoding → validators → a JSON game bundle on disk.
- **Phase 2**: the engine builds the world from `world.json`; NPCs move via **schedules + shortest-path routing**; NPC conversation uses **live APIs** when a key is configured, with a deterministic **scripted fallback** when no key is present. Prompts are assembled from that NPC's own `identity.json` + `memory.json`; `truth.json` stays engine-only.

![System Architecture: Generation & Play](assets/system_architecture.png)

- **Vector SVG**: [assets/system_architecture.svg](assets/system_architecture.svg)
- **High-Res PNG (2x)**: [assets/system_architecture.png](assets/system_architecture.png)

---

## 🎨 Clean Engineering Diagrams

All diagrams are designed with a minimalist light theme (simple boxes, clear arrows, zero clutter) and available in PNG and SVG formats:

| # | Diagram Title | Where Used | Formats |
|---|---|---|---|
| **01** | **[System Architecture: Generation & Play](assets/system_architecture.png)** | Section 3: Phase 1 staged generation + Phase 2 play loop | [PNG](assets/system_architecture.png) • [SVG](assets/system_architecture.svg) |
| **02** | **[Runtime Dispatch: Body & Voice](assets/decision_engine_dispatch.png)** | Section 4: How an NPC turn routes to schedule + shortest path or prompt assembler + live API | [PNG](assets/decision_engine_dispatch.png) • [SVG](assets/decision_engine_dispatch.svg) |
| **03** | **[Knowledge Isolation & Spoiler Firewall](assets/town_knowledge_diffusion.png)** | Section 5: Per-NPC knowledge and the engine-only `truth.json` boundary | [PNG](assets/town_knowledge_diffusion.png) • [SVG](assets/town_knowledge_diffusion.svg) |

---

## ⚙️ How It Works

### Phase 1 — Generation (local, before play)
1. **Player settings**: `mystery_type` (theft / disappearance / murder / random), `tone` (cozy ↔ dark), `difficulty`.
2. **Fast blueprint generation**: the fine-tuned 1B model emits a compact blueprint that the deterministic compiler turns into the bundle; the staged 3B baseline emits `world → cast → truth (+clues) → per-NPC files` with JSON-schema checks.
3. **Validation**: every stage is checked (schema, cross-references, graph connectivity, timeline, solvability, unique culprit); the fast route's compiler validates and proves candidate-elimination solvability before atomically publishing a bundle.
4. **Bundle on disk**: `world.json`, `truth.json` (engine-only), `clues.json`, and `npcs/<id>/identity.json` + `memory.json`.
5. Everything runs on the player's machine — **the fine-tuned model never runs during play**.

### Phase 2 — Play (~10 minutes)
1. **World**: the engine loads the bundle read-only and builds the town (3–4 locations from a fixed type enum → placeholder tiles).
2. **Body**: NPCs follow simplified schedules using shortest-path (Dijkstra) routing and perceive events only in their own location.
3. **Player loop**: walk, examine ~4–6 clues, type free-text questions to 5–6 NPCs, watch the visible timer.
4. **Voice**: each reply comes from a live API when a key is configured; otherwise authored scripted NPCs keep the game playable. A live prompt contains only that NPC's `identity.json`, `memory.json`, and chat history — `truth.json` never leaves the engine (enforced by tests).
5. **Verdict**: the journal records clues; the player accuses **who / how / why**; the engine checks the accusation against `truth.json` → win or lose.

---

## ⚡ Quick Start: Runtime Conversation

**No key required.** With `FABULA_CONVERSATION_MODE` unset (`auto`) and no provider key, the game uses deterministic scripted NPCs that can reveal clues and finish the mystery. Start here to play or run offline:

```powershell
python -m pip install -e .
python -m pytest -q
python -m fabula   # opens the game menu: ready cases, Kaggle, or local generation
```

**Optional live voice.** Set one key and `auto` resolves to that provider:

```powershell
$env:GEMINI_API_KEY = "your-gemini-key"   # or $env:XAI_API_KEY = "..."
$env:FABULA_CONVERSATION_MODE = "auto"
```

Use `live` to require a key and fail clearly if it is missing, or `scripted` as a hard kill switch that never constructs a provider. Keys are read from the environment or an untracked JSON file (`FABULA_KEYS_FILE`) and are never written to a bundle or log. See **[docs/conversation.md](docs/conversation.md)** for the mode matrix, model overrides, privacy, toggles, troubleshooting, and evaluation notes.

---

## 🧩 Generate & Play a Mystery

### Fast Neurosymbolic Generation (< 30s)
Using the fine-tuned edge model (`Llama-3.2-1B-Instruct.Q4_K_M.gguf`), pre-game generation runs in **seconds — typically ~10–30 s on CPU, faster with GPU offload** — with mathematical candidate-elimination solvability ($|C| = 1$):

```powershell
python -m pip install -e .
python -m pip install llama-cpp-python --prefer-binary --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cpu

# Generate a validated, solvable mystery case
python -m fabula generate --fast --model models/Llama-3.2-1B-Instruct.Q4_K_M.gguf --type theft --out bundles/my-case

# Play the investigation in the UI
python -m fabula play --bundle bundles/my-case
```

### Legacy Staged Generation (Qwen2.5-3B)
For baseline ablation and multi-stage JSON generation:

```powershell
python -m fabula model check
python -m fabula generate --type theft --seed 1 --out bundles/my-case
```

Generation runs before play and writes `world.json`, `truth.json`, `clues.json`, and per-NPC `identity.json`/`memory.json`. The engine validates every stage, atomically publishes only a complete bundle, and proves solvability. See **[docs/neurosymbolic_generation_architecture.md](docs/neurosymbolic_generation_architecture.md)** and **[docs/local-generation.md](docs/local-generation.md)** for detailed benchmarks and architecture.

---

## 🚀 8-Week Implementation Roadmap

```text
Week 1: Decisions, frozen schemas, project setup (schema-freeze sign-off)
Week 2: Symbolic skeletons (theft/disappearance/murder); simulation & conversation foundations
Week 3: Training-data pipeline; mocked staged generator
Week 4: Baseline comparison + first QLoRA fine-tune on Kaggle T4
Week 5: Local model runtime + UI on mock generation
Week 6: End-to-end integration + first probe runs
Week 7: Evaluation, playtests
Week 8: Fixes, report, licence review, release decision
```

> **Compute requirements**: generation runs on the player's CPU (with a loading screen); fine-tuning runs on free Kaggle T4 GPUs (QLoRA + Unsloth); play needs no local model. Live API keys are optional; without one, the scripted fallback keeps the game playable.

---

## 📚 Citation & License

If you use Fabula, cite the Research Square preprint **“Neural Sketches, Symbolic Proofs: A Two-Tier Neurosymbolic Pipeline for Fast, Solvable AI-Generated Mysteries”** and the Zenodo artifact release. DOIs are pending deposit and will be added here and in [CITATION.cff](CITATION.cff) once assigned. Machine-readable metadata and the upload checklist are in [docs/publication/PUBLICATION_HANDOFF.md](docs/publication/PUBLICATION_HANDOFF.md).

- **Code**: Apache License 2.0 — see [LICENSE](LICENSE).
- **Paper, technical report, synthetic data, evaluation records, and original diagrams**: CC BY 4.0.
- **Model weights**: not included in this repository; upstream Qwen2.5 (Apache-2.0) and Llama 3.2 Community License terms apply — see [NOTICE](NOTICE) and [models/model_manifest.json](models/model_manifest.json).
