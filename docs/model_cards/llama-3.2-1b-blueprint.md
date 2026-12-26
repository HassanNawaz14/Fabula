# Fabula Fast Blueprint Model — Llama-3.2-1B-Instruct QLoRA

## Model details

| Field | Value |
|---|---|
| Repository artifact | `Llama-3.2-1B-Instruct.Q4_K_M.gguf` |
| Base model | `Llama-3.2-1B-Instruct` (trained from `unsloth/Llama-3.2-1B-Instruct-bnb-4bit`) |
| Fine-tuning | QLoRA SFT, rank 16, alpha 16, response-only loss |
| Output format | Fabula Compact Blueprint DSL |
| Quantization | Q4_K_M GGUF, approximately 750 MB |
| SHA-256 | `f93e2cbb18e5f7fc4c623551faae97d642c53ba47400e16af483a775d9c0181b` |
| License | Llama 3.2 Community License (base model and derivative) |
| Weights in Git | No |

Training configurations and scripts are in `training/scripts/kaggle_student_qlora.py` and `training/notebooks/fabula_student_qlora.ipynb`. The manifest entry is in `models/model_manifest.json`.

## Intended use

Pre-play generation in the Fabula two-tier neurosymbolic pipeline. The model emits a compact DSL sketch; the deterministic `BlueprintCompiler` then expands it into a validated multi-file mystery bundle, enforces schemas, and proves solvability. The model is not intended for live NPC conversation, factual question answering, or high-stakes decisions.

It can be used as a local runtime model for mystery generation with the compiler, or as a research artifact for studying constrained small-model generation and symbolic repair.

## Training data

The student was trained on 1,200 compiler-verified compact DSL samples. Targets are deterministic Python-generated sketches from `src/fabula/generation/synthetic_blueprint.py`, not outputs or distillation from a teacher language model. Seed-based train/validation/test partitions are 1,200/150/150. The generation code is the authoritative provenance.

## Evaluation

Evaluation used the Fabula CPU harness on 44 included fast-route records: 5 cold runs, 30 warm runs, and 9 repeated-seed runs; two discarded warm-up records are excluded from the analysis.

- **Construction validity:** 44/44 included records produced schema-valid bundles and passed the compiler's solvability proof.
- **End-to-end latency:** mean 9.80 s cold (n=5) and 9.03 s warm (n=30) on the recorded CPU environment.
- **Prompt adherence:** deterministic provenance analysis found no novel outline lines in the included records; generated sketches stayed within the compiler's templates. This is template adherence, not evidence of creative originality.
- **Repeatability:** on repeated-seed probes at temperature 0.6, one of five seeds produced one distinct bundle across repeats; the other four produced two distinct bundles.

Raw records and analysis are in `evaluation/generation_comparison/` and `evaluation/generation_comparison/analysis/`.

## Limitations and risks

- The deterministic generator follows a narrow set of locations, crime patterns, and clue roles; the model may produce repetitive or generic mysteries and may leak internal IDs in prose.
- The compiled contract guarantees structural validity and solvability, not literary quality or narrative freshness.
- The reported evaluation is small and from a single recorded hardware environment; it is not a population benchmark.
- The base model's safety behavior can be altered by fine-tuning; generated mystery text should be reviewed before public display.

## License and attribution

Use is governed by the Llama 3.2 Community License. Users must comply with its acceptable-use, attribution, and redistribution terms. The fine-tuned weights are not distributed in this repository. The model card and original documentation are CC BY 4.0.
