# Research Square Submission Metadata

Use this page to fill the Research Square submission form. The manuscript PDF is `docs/paper/main.pdf`.

## Title
Neural Sketches, Symbolic Proofs: A Two-Tier Neurosymbolic Pipeline for Fast, Solvable AI-Generated Mysteries

## Authors
1. Hafiz Muhammad Hassan (corresponding author) — National University of Computer and Emerging Sciences (FAST-NUCES), Lahore, Pakistan — hafizhassan142003@gmail.com
2. Muhammad Ibrahim — National University of Computer and Emerging Sciences (FAST-NUCES), Lahore, Pakistan — [coauthor email to provide]
3. Shanzey Shahid — National University of Computer and Emerging Sciences (FAST-NUCES), Lahore, Pakistan — [coauthor email to provide]

ORCID identifiers are optional and not supplied.

## Abstract
Language models can invent a premise and a cast, but a playable mystery also needs global consistency, clue-grounded fairness, and a deductive path to one culprit. Asking a small model to emit that structure as JSON multiplies output tokens and creates cross-stage contradictions. We present a two-tier neurosymbolic generation pipeline for Fabula, a single-player mystery game. Its fast route fine-tunes a 1B Llama-3.2 model to emit a compact, line-oriented blueprint sketch. A deterministic compiler expands the sketch into a validated bundle---world, ground truth, clues, and per-NPC knowledge---and proves candidate-elimination solvability before publishing it. A staged 3B Qwen2.5 route that serialises the bundle as JSON serves as a baseline. Across 44 fast-route runs on a consumer laptop CPU, 44/44 were schema-valid and solvability-proved; warm generation averaged 9.03 s (279 output tokens at 31.0 tokens/s, 1.48 GB peak RSS). The staged route averaged 657.7 s over two valid runs (5.27 tokens/s, 3.55 GB) and failed validation once in three cold attempts, a 72.8× latency gap. A four-case rubric scored mystery coherence at 4.25/5 and NPC identity/memory consistency at 4.00/5, but clue relevance at 2.25/5 and prose at 2.75/5. A provenance audit shows that the 1B sketches remain template-adjacent: the compiler supplies structural bookkeeping and fairness guarantees, not narrative specificity. Code, 17 validated cases, and evaluation records are released for replication.

## Keywords
language models; neurosymbolic AI; procedural content generation; mystery games; QLoRA; edge inference

## Suggested fields
- Article type: Research preprint
- License: CC BY 4.0
- Subject areas: Artificial Intelligence; Software Engineering; Game Design
- Corresponding author: Hafiz Muhammad Hassan
- Code availability: https://github.com/HassanNawaz14/Fabula
- Data availability: 17 curated bundles and evaluation records on GitHub; 300-scenario synthetic corpus regenerated with `python data/scripts/collect.py` and deposited in the Zenodo artifact release.
- Competing interests: The authors declare no competing interests.
- Funding: This research received no specific grant from any funding agency in the public, commercial, or not-for-profit sectors.
- AI disclosure: The manuscript's declarations section documents the use of AI coding and writing tools; authors should review the current Research Square policy and the statement before submission.

## Declarations already in the manuscript
The paper contains Data Availability, Author Contributions, Funding, Competing Interests, and AI Use declarations. Enter the coauthor emails above in the submission system; they are intentionally not stored in the repository.
