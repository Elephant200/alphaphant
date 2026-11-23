# Current Status

The Alphaphant algorithm is done and frozen. The user is writing the paper. Consult the user wherever documentation and code disagree.

## Method

- The frozen algorithm is v1.
- The v1 benchmark result is `paper/data/v1-benchmark.json`: top-1 84.3% (macro 81.8%), MRR 0.881.
- The v1 tuning-set result is `paper/data/v1-tuning.json`: top-1 87.9%.
- The paper's ablation tables are in `paper/figures/ablations.md`.
- Tuning data is `dataset/elephants-alive/benchmark/tuning_final.csv`. It shares no elephant with `benchmark_final.csv`. Compare new checkpoints on `tuning_final.csv` only.
- The tear-profile extraction producer slug is `alpha-tear-v1`.

## Pipeline

Shared preparation retrieves photos, runs ear segmentation and landmark detection, and resolves both ears. Alphaphant extracts one signed tear profile per alpha scale for each ear, computes ear similarities for corresponding sides, takes the log-mean-exp per side as the left score and right score, and averages them into the candidate score.

SAM3 supplies segmentation. YOLO supplies landmarks. Alpha-shape extraction supplies tear profiles.

## Documentation

- [Architecture](architecture.md): ownership, dependencies, and caches.
- [Pipeline](pipeline.md): extraction and scoring.
- [Evaluation](evaluation.md): identity-retrieval evaluation.
- [Context](context.md): terms and definitions.
