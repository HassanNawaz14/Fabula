# Fabula — Evaluation Guide

**Scope of this guide:** **Dataset Generation** (covered in depth) and the **UI** (essential info only). This guide explains *what* each component is, *why* it exists, and *how* the pieces fit together — no raw implementation code is included. Use it before and during evaluation to understand the Synthetic Dataset Generation pipeline end to end.

---

## 1. About Fabula (one-minute summary)

Fabula is a small, single-player, kind-of-open-world Python mystery game.

- **3–4 named locations**, **5–6 NPCs**, **~4–6 clues**, **~10-minute session**.
- Mystery types (v1): **theft, disappearance, murder**. Solution is always **who / how / why**.
- The whole game is **generated before play** by a fine-tuned small LLM into a validated JSON bundle. During play, a headless Python engine runs the world and NPCs move via classical AI; NPC conversation uses live APIs (when a key is configured) or a deterministic authored scripted fallback. The fine-tuned model never runs during play.

---

## 2. Two-phase design (the backbone of everything)

| Phase | When | What runs | LLM involved |
|-------|------|-----------|--------------|
| **Generation** (Phase 1) | Before play, on the player's machine | Fine-tuned model → validated JSON bundle | Fine-tuned model (local, CPU-class) |
| **Play** (Phase 2) | ~10-minute session | Python engine builds the world from JSON; classical AI for movement; live API or scripted fallback for NPC speech | Live API / scripted fallback. **No fine-tuned model at runtime.** |

Evaluation in this guide focuses on Phase 1 (Dataset Generation). Phase 2/UI is included only where it touches generation (loading screen, case picker, bundle playback).

---

# 3. Dataset Generation pipeline (thorough)

## 3.1 Purpose

Generation produces a self-contained **game bundle** — a set of JSON files describing one complete mystery — entirely on the player's machine before play begins. The bundle encodes:

- The town, locations, and cast (world)
- The ground-truth account of the crime (engine-only)
- Clues and where/how they are revealed
- Each NPC's isolated identity and private knowledge (identity + memory)

The player cannot see `truth.json`, and no NPC ever receives another NPC's data in its prompt. This is the **spoiler firewall**, enforced by tests, not by prompt wording.

## 3.2 Architecture overview — two generation routes

Fabula supports two routes that produce the same bundle shape:

1. **Neurosymbolic Mystery Synthesis (`--fast`)** — the primary, high-performance route. A fine-tuned 1B edge SLM emits a tiny "Compact Blueprint DSL" (~140 tokens), and a deterministic Python `BlueprintCompiler` compiles it into the full bundle, including a mathematical solvability proof.
2. **Legacy Staged Generation** — the multi-stage JSON pipeline (world → cast → truth+clues → per-NPC identity/memory) run by a fine-tuned 3B model with grammar-constrained decoding, validators, and retries. Retained for baseline comparisons and ablations.

Both routes are validated before the bundle is published atomically to disk. Generation runs **once, locally, before play**.

## 3.3 Route A — Neurosymbolic Mystery Synthesis (`--fast`)

### Step 1 — Neural story planning (edge SLM)
The fine-tuned **Llama-3.2-1B-Instruct** (Q4_K_M GGUF, ~770 MB) is conditioned on player settings (`mystery_type`, `tone`, `difficulty`, `seed`) and emits a **Compact Blueprint DSL** — roughly 140 tokens in ~11 seconds — defining:

- Crime type, motive, method, culprit
- Suspect cast and alibis
- Clue linkages
- Timeline beats
- Per-NPC knowledge lines

No heavy grammar masking stalls; the output is deliberately small and fast.

### Step 2 — Symbolic compilation & verification
A deterministic Python `BlueprintCompiler` (~2.09 ms) maps the DSL into the complete frozen Pydantic bundle:

- Spatial topology (2D walkable graph, 4 locations)
- Schedule alignment to crime-timeline events
- Epistemic memory slicing (who saw what, alibis, culprit secret `did` fact + cover story)
- **Solvability proof** via epistemic candidate elimination: guarantees exactly one culprit set (`|C| = 1`), every innocent has a clue-backed alibi, timeline has no contradictions, location graph is connected

### Benchmarks (route A)
- **Legacy 9-stage JSON (Qwen-3B)**: ~7,500 tokens, 9 GBNF grammars, 35–40 minutes on CPU
- **Neurosymbolic (Llama-1B)**: ~140 tokens, 0 grammar stalls, ~24.2 s cold / ~11 s warm on CPU (~150× speedup)
- Cold pre-game latency drops to **< 25 seconds** with 0 validation errors

### Fallback
If the fast model file is missing, generation still finishes in seconds using a deterministic built-in sample library. The CLI prints `Blueprint: model` or `Blueprint: synthetic` plus the fallback reason.

## 3.4 Route B — Legacy Staged Generation

The model produces the bundle in **four sequential stages**, each parsed and validated before the next starts:

| Stage | Input → Output |
|-------|----------------|
| 1 | settings → world |
| 2 | world → cast |
| 3 | world + cast → truth + clues |
| 4 | world + cast + clues + npc_id → identity + memory (once per NPC; culprit stage also receives `truth`) |

### Constrained decoding
Each stage compiles one JSON-schema / GBNF grammar from frozen Pydantic models so the model emits valid, structured output:

- `pattern`, `minLength`, `maxLength`, and schema metadata are stripped before compilation (llama.cpp would otherwise expand `maxLength` into deeply nested rules and overflow its grammar compiler). Pydantic still enforces the original limits after parsing.
- Array cardinality (`minItems`/`maxItems`) is retained so the model cannot emit too few locations, NPCs, clues, or accusation options.
- For NPC stages, `identity.id`, `memory.npc_id`, and every `fact.who` are pinned to the requested NPC id so memory files stay isolated.

### Validator + retry loop
After every stage the validator checks:

- Schema validity
- Cross-reference integrity
- Graph connectivity
- Timeline consistency
- Solvability
- Unique-culprit rule

Failure → retry the stage up to N times (default 3, configurable). Model/setup failures are terminal. The bundle is written to a temporary directory and atomically swapped into place only after full validation; a failed run leaves any previous bundle untouched.

### Final-repair step (engine-only, never enters a prompt)
Because a small model can omit a structurally required culprit detail, two repairs run after all stages:

1. If the culprit memory has no secret `did` fact, add a truth-backed account fact (crime type/target/location + solution `how`), marked `secret` with `hide` disclosure.
2. If no clue implies a culprit-owned fact, link the crime-scene clue (preferring an `examine` clue) to the culprit's account fact.

These repairs come from `truth.json` but run **only in the engine**, never in a prompt, and guarantee a solvable case without exposing `truth.json` to the player or any NPC.

## 3.5 How the generation models were built (training pipeline)

All training data is 100% synthetic — **no scraping, no copyrighted literature** — via a synthetic-to-natural pipeline inspired by MuSR:

1. **Symbolic scenario generator** (plain Python, deterministic seeds, one template per v1 mystery type) creates crime skeletons: type, culprit, motive, means, opportunity, timeline, clue graph, alibis, per-NPC knowledge.
2. **Teacher LLM expansion** (open-weight model, e.g. Qwen2.5-7B-Instruct, Apache 2.0) expands each skeleton into full stage JSON in the target schema. Teacher licence terms are verified before training on its outputs.
3. **Validator filter** discards malformed/inconsistent examples; keeps verified `(settings + stage input) → stage JSON` pairs.
4. **SFT dataset**: 1,500–3,000 verified examples, balanced across mystery types, varied by setting/cast size/culprit type/difficulty/tone.
   - Final dataset: **2,558 pairs across 300 scenarios**
   - `train.jsonl` 2,048 pairs (seeds 0–79), `val.jsonl` 256 pairs (seeds 80–89), `test.jsonl` 254 pairs (seeds 90–99)
   - Audited: 0 schema errors, 0 spoiler leaks

### Fine-tuning
- **Models**: ~1B `Llama-3.2-1B-Instruct` (fast blueprint route) and 3B `Qwen2.5-3B-Instruct` (legacy staged route)
- **Method**: QLoRA supervised fine-tuning with **Unsloth on Kaggle T4** (LoRA rank 16)
- **Export**: quantised **GGUF Q4_K_M** for local CPU inference (~1.93 GB / ~1.80 GiB)
- Fine-tuning teaches format reliability, schema adherence, and scenario/NPC style — **not** general knowledge
- Baselines (base model + prompting, large API model) are run for comparison; fine-tune must show measurable benefit

### Model artifacts (gitignored weights, committed manifests)
| Route | Model | Size | SHA-256 |
|-------|-------|------|---------|
| Fast (blueprint) | `Llama-3.2-1B-Instruct.Q4_K_M.gguf` | ~770 MB | see `models/model_manifest.json` (`fast_model`) |
| Staged | `Qwen2.5-3B-Instruct.Q4_K_M.gguf` | 1,929,902,688 bytes (1.80 GiB) | `7EDCCECCF2201E6859520209F9BA578B350F52C6CEB29826E3E0C8D042C067DC` |

Runtime: `llama-cpp-python 0.3.36` CPU wheel, context 4096 tokens (overridable via `FABULA_MODEL_CTX`).

## 3.6 Game bundle — output of generation

```
<out>/
  world.json            # scenario meta, locations (fixed type enum), NPC roster, start positions, schedules
  truth.json            # ENGINE ONLY — ground truth; never sent to any API or NPC prompt
  clues.json            # clue definitions, placement, reveal rules
  npcs/<npc_id>/
    identity.json       # persona, traits, speech style, goals, relationships
    memory.json         # structured facts (what NPC knows/hides/lies about + cover story)
```

### Structured facts (in `memory.json`)
Each fact carries:
- `source` ∈ {did, witnessed, heard, inferred}
- `disclosure` ∈ {volunteer, if_asked, hide, lie}
- optional `reveal_requires` (a clue that must be presented first) and `cover_story_id`

### Who knows what
- Only the **culprit(s)** hold the true account of the crime.
- Non-culprits hold partial observations plus their own unrelated secrets (red herrings).
- Culprit lies are **authored, not improvised**: a `cover_story` (claim + supporting facts) is generated with the scenario so lies stay consistent.

### Bundle rules
- NPC files are isolated — no cross-NPC content beyond that NPC's own relationships/observations.
- Shipped bundle is read-only during play; runtime additions (chat history, facts the player told an NPC) live in session state only.
- `truth.json` is engine-only: used to validate the bundle and check accusations, never sent to any API or NPC prompt.

## 3.7 Spoiler firewall

The engine owns `truth.json`. It is never included in any prompt or API request. An NPC prompt may contain only:

- that NPC's `identity.json`
- that NPC's `memory.json`
- that NPC's own chat history / session facts
- player input

Enforcement is **by tests** (e.g., no NPC prompt ever contains `truth.json` content or another NPC's files), not by prompt wording.

## 3.8 Running generation (CLI)

```powershell
# Fast route (game UI default)
python -m fabula generate --fast --type theft --tone cozy --difficulty normal --seed 1 --out bundles/my-case

# Legacy staged route
python -m fabula generate --type theft --seed 1 --out bundles/my-case
```

Key options:

| Option | Values / default |
|--------|------------------|
| `--type` | theft, disappearance, murder, random (default random) |
| `--tone` | cozy (default), neutral, dark |
| `--difficulty` | easy, normal (default), hard |
| `--seed` | integer; generated and printed when omitted |
| `--out` | `bundles/latest` by default, or `FABULA_GENERATION_OUT` |
| `--retries` | per-stage attempts (default 3) |
| `--model` | GGUF path override |
| `--fast` | neurosymbolic blueprint pipeline |

Environment overrides: `FABULA_MODEL_PATH`, `FABULA_FAST_MODEL_PATH`, `FABULA_MODEL_CTX`, `FABULA_MODEL_THREADS`, `FABULA_MODEL_GPU_LAYERS`, `FABULA_GENERATION_OUT`, `FABULA_GENERATION_RETRIES`.

`python -m fabula model check` verifies the resolved GGUF path, size, SHA-256, and manifest comparison (mismatch = hard failure, exit 2).

## 3.9 Benchmarks & what to evaluate

The project provides `evaluation/generation_benchmark.py` (fixture mode needs no model; real mode is opt-in via `FABULA_MODEL_TESTS=1` and a verified GGUF). It records per-stage elapsed time, prompt/output tokens, attempts, retries, failures, hardware, model path/hash/manifest, and peak RAM. Reports go to `evaluation/results/` (gitignored).

A separate harness `evaluation/generation_comparison/fabula_eval.py` runs pre-registered plans comparing the fast (1B) and staged (3B) routes across seeds, recording end-to-end time, load/inference/Python time, throughput, DSL coverage, schema validity, validator issues, and solvability — with blind rubric case sheets for human scoring (dimensions: logical consistency, mystery coherence, clue relevance, NPC identity/memory consistency, solvability, narrative quality).

---

# 4. UI (essential info only)

## 4.1 Purpose
The UI is a thin layer on top of the headless Python engine. The simulation core has **zero UI imports**; all game logic lives in the engine, and the UI only renders and captures input. Engine choice (Pygame vs Arcade) is a human gate (default Pygame).

## 4.2 Key screens / flows
- **Start menu / case picker**: choose a ready-to-play case from `bundles/library/` or trigger local generation.
- **Generation / loading screen**: shown during pre-game generation (fast route targets <25 s; staged route may take tens of minutes — no time promises are shown for staged until benchmark numbers are final).
- **Map view**: walk the tiny town (3–4 locations from a fixed type enum → pre-made placeholder tiles; no generated art).
- **Dialogue**: free-text conversation with NPCs; each reply comes from a live API when a key is configured, otherwise the authored scripted fallback.
- **Journal**: auto-records discovered clues and key statements.
- **Timer**: visible countdown for the ~10-minute session.
- **Accusation UI**: player accuses who / how / why; the engine checks against `truth.json` → win / lose.
- **Settings**: conversation mode (`auto`/`live`/`scripted`), provider keys (environment or untracked local file; never in bundles/logs), generation preferences.

## 4.3 UI ↔ generation connection
- The UI **triggers** generation (`python -m fabula generate`) and reads the resulting bundle.
- After a successful generation, the bundle is published atomically and the UI loads it for play.
- The fast route is what the game UI uses by default; the staged route is available via CLI for baselines/ablations.
- No raw UI code is needed for evaluation; what matters is that the UI consumes the same validated bundle the generator produces.

---

# 5. How generation and UI connect (evaluation checklist)

1. Player picks settings (mystery type, tone, difficulty, seed) in the UI or CLI.
2. Generator runs locally → emits DSL (fast) or staged JSON (legacy) → validators/repairs run → bundle published atomically to `bundles/<case>`.
3. Loading screen shows during generation; on success the case appears in the case picker.
4. UI loads `world.json`, `truth.json` (engine-only), `clues.json`, and per-NPC `identity.json`/`memory.json`.
5. Play begins: engine builds the world, NPCs move by schedule + shortest path, player talks to NPCs (live API or scripted fallback), journal/timer run, accusation checked against `truth.json` → win/lose.

**For evaluation, pin the model file/hash, settings, seed, and generator route for every case.** Never pool bundles of unknown provenance.

---

# 6. Glossary

| Term | Meaning |
|------|---------|
| Bundle | The set of JSON files produced by generation and consumed by the engine |
| Truth / ground truth | `truth.json`; what actually happened — engine-only |
| Culprit(s) | NPC(s) whose memory holds the true account of the crime |
| Red herring | An NPC secret unrelated to the crime that makes suspicion ambiguous |
| Disclosure policy | Per-fact rule (`volunteer`, `if_asked`, `hide`, `lie`) for what an NPC may say |
| Cover story | Authored false account a culprit/secret-holder gives instead of the truth |
| Spoiler firewall | Rule that no NPC prompt ever contains `truth.json` or another NPC's files |
| Staged generation | Producing the bundle in sequential, separately validated steps |
| Gated reveal | Engine injects a secret fact into a prompt only after the required clue is presented |
| Body / Voice | Classical AI (movement, schedules) vs live API (conversation) |
| Compact Blueprint DSL | Tiny token-dense intermediate emitted by the 1B model in the fast route |
| QLoRA | Quantised Low-Rank Adaptation — lightweight fine-tuning method |
| GGUF | Quantised model file format for local CPU inference (llama.cpp) |

---

**Sources of truth consulted:** `docs/features.md`, `docs/FABULA_DEVPLAN_SOURCE.md`, `docs/md/DOCUMENTATION.md`, `docs/local-generation.md`, `training/README.md`, `evaluation/generation_comparison/RUBRIC.md`. On any conflict, `docs/features.md` and `docs/FABULA_DEVPLAN_SOURCE.md` win.
