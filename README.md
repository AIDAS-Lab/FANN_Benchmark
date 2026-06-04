# Revisiting Filtered ANN Benchmarks: A Hardness-Controlled Benchmark Generator

Official code and benchmarks for our paper introducing **α-Hardness**, an execution-driven
query-level hardness metric for filtered approximate nearest neighbor (FANN) search, and
**HCBGen**, a hardness-controlled benchmark generator.

> **TL;DR** — Hybrid (vector + filter) benchmark difficulty depends heavily on how the workload
> is constructed. We define a principled hardness metric that aligns with real search performance,
> and use it to generate controllable, realistic, and privacy-preserving FANN benchmarks.

📄 [Paper](https://www.vldb.org/pvldb/) · 🌐 [Project Page](https://aidas.snu.ac.kr) · 📊 VLDB 2026

---

## Motivation

Filtered ANN search must satisfy both vector similarity and structured predicates. But real hybrid
workloads are rarely shareable, so evaluations rely on ad-hoc synthetic constructions — and the same
vector dataset can yield wildly different rankings depending on label-synthesis choices. Common
proxies like *selectivity* and *correlation* fail to order queries by true difficulty.

## Key Ideas

- **α-Hardness** — models FANN execution as a conditional chain (fetch → scan) and quantifies
  difficulty via the *over-fetch factor* α(q;K). It is index-free, strategy-conditioned, and aligns
  monotonically with empirical recall–QPS (Spearman ρ ≤ −0.7).
- **HCBGen** — uses α-Hardness as an explicit control signal to:
  - **Stress test** with coarse bias modes (High / Low / Random)
  - **Approximate real workloads** by matching a target hardness distribution (Match-PDF)
  - **Share workloads privately** via hardness specifications instead of raw query logs

## Repository Structure

```
.
├── hardness/        # α-Hardness estimation
├── generator/       # HCBGen: label generation + hardness-controlled acceptance
├── strategies/      # FANN baselines & hybrid indices (Post/Pre Filter, NHQ, ACORN, UNG, RWalks)
├── datasets/        # Dataset loading & label synthesis
├── scripts/         # Reproduce experiments and figures
└── README.md
```
<!-- 실제 디렉토리 구조에 맞게 수정하세요 -->

## Installation

```bash
git clone https://github.com/yoon123seul/hardness_aware_fann_benchmarking.git
cd hardness_aware_fann_benchmarking
pip install -r requirements.txt
```

## Quick Start

```bash
# 1. Estimate α-Hardness for a workload
python -m hardness.estimate --dataset sift1m --k 10

# 2. Generate a hardness-controlled benchmark (coarse bias mode)
python -m generator.run --base sift1m --mode high --num-queries 10000

# 3. Generate a benchmark matching a target hardness profile
python -m generator.run --base sift1m --match-pdf target_profile.json
```
<!-- 실제 진입점/인자에 맞게 수정하세요 -->

## Datasets

| Type | Datasets |
| --- | --- |
| Vector base | SIFT1M, GIST1M, GloVe1M |
| Semi-real | arxiv, LAION1M, TripClick, YFCC |

## Citation

```bibtex
@article{lim2026fann,
  author  = {Lim, Mintaek and Kim, Dogeun and Kim, Minwoo and Do, Jaeyoung},
  title   = {Revisiting Filtered ANN Benchmarks: A Hardness-Controlled Benchmark
             Generator for Realistic Evaluation},
  journal = {Proceedings of the VLDB Endowment (PVLDB)},
  volume  = {14},
  number  = {1},
  year    = {2026}
}
```

## License

Released under the [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) license.
