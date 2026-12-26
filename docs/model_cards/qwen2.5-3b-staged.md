# Fabula Staged JSON Baseline — Qwen2.5-3B-Instruct QLoRA

## Model details

| Field | Value |
|---|---|
| Repository artifact | `Qwen2.5-3B-Instruct.Q4_K_M.gguf` |
| Base model | `Qwen2.5-3B-Instruct` (trained from `unsloth/Qwen2.5-3B-Instruct-bnb-4bit`) |
| Fine-tuning | QLoRA SFT, rank 16, alpha 16, response-only loss, 2 epochs |
| Output format | Staged JSON documents (world, cast, truth/clues, NPC identity/memory) |
| Quantization | Q4_K_M GGUF, 1.93 GB |
| SHA-256 | `7edcceccf2201e6859520209f9ba578b350f52c6ceb29826e3e0c8d042c067dc` |
| License | Apache License 2.0 (base model and derivative) |
| Weights in Git | No |

Training configurations and scripts are in `training/scripts/kaggle_qlora_sft.py` and `training/notebooks/fabula_qlora_sft.ipynb`. The manifest entry is in `models/model_manifest.json`.

## Intended use

Research baseline and staged-route generator for Fabula. Unlike the fast route, this model emits natural-language JSON for multiple pipeline stages and is validated by the same Fabula validation stack, without relying on the Compact Blueprint DSL compiler route. It is not intended for live NPC conversation or high-stakes decisions.

## Training data

The staged SFT dataset contains 2,558 stage pairs across 300 deterministic skeletons. A separate teacher model, `Qwen2.5-7B-Instruct` (Apache 2.0), produced the staged targets used for this 3B baseline; the data generation script is `training/scripts/kaggle_teacher_expansion.py`. Disjoint seed splits contain 2,048 training, 256 validation, and 254 held-out test pairs. This teacher-distillation provenance applies only to the 3B staged route, not to the 1B fast blueprint route.

## Evaluation

Four staged-route records were available: three cold runs (two valid, one validation failure) and one repeated-seed run (valid).

- **Construction validity:** 3/4 records produced schema-valid bundles and passed the validation/solvability checks; all three surviving bundles were solvable.
- **End-to-end latency:** 623.2 s and 692.2 s in the two cold runs, and 1363.3 s in the repeated-seed run, on the recorded CPU environment.
- **Output size:** the model emitted thousands of JSON tokens per attempt, contributing to substantially higher latency and memory use than the fast route.
- **Rubric note:** the four-bundle human rubric audit is reported separately in the paper and is too small to support population claims.

Raw records, failure traces, and analysis are in `evaluation/generation_comparison/` and `evaluation/generation_comparison/analysis/`.

## Limitations and risks

- Large free-form JSON outputs are fragile: a single schema violation can fail an entire case, and the observed sample had a relatively high failure rate.
- Staged generation is slow on CPU and uses substantially more memory than the fast blueprint route.
- The rubric and run sample are small; results are not a population benchmark and include no claim about literary quality.
- As with any fine-tuned language model, output should be reviewed for inappropriate content or unintended disclosure before public display.

## License and attribution

The base model and its fine-tuned derivative are subject to the Apache License 2.0 and the upstream Qwen model terms. The fine-tuned weights are not distributed in this repository. The model card and original documentation are CC BY 4.0.
