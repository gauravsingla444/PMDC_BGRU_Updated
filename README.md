# MS-ISSA-VAE-KAN-PMDC-BGRU

Reference implementation for **"Multi-Swarm Improved Sparrow Search Optimized
Variational Encoder with Kolmogorov–Arnold Networks and Bidirectional Multiscale
Dilated Convolutional Recurrent Architecture for Maize Leaf Disease Detection and
Classification"** (IJIES, under revision).

Every table and figure in the paper is produced by a script in `scripts/`, and
every number quoted in the text is re-derivable from `results/per_seed_accuracy.csv`.
`pytest` enforces that: `tests/test_paper_numbers.py` fails if a value in the
manuscript drifts away from the released per-run data.

---

## Why this repository exists

The reviewers asked for things that prose cannot settle. Each one is answered by
code here:

| Reviewer point | What was wrong | Where it is fixed |
|---|---|---|
| R1-1 Drawbacks asserted without data | Section 2 claims had no measurement | `scripts/12_ablation.py`, `scripts/07_tuner_study.py`, `scripts/01_dedup_audit.py` → Section 2.5 (prose) + Tables 2, 6, 9, 11, 12 |
| R1-2 No notation list | many symbols, no glossary | Table 1 of the paper; symbols match the code |
| R1-3 Comparison not apples-to-apples | baselines evaluated only on our splits | `scripts/06_published_protocol.py` → Table 8 |
| R1-4 `p < 0.05` from 5 seeds is unreachable | exact floor at n=5 is 0.0625 | `src/stats.py`, `scripts/05_stats.py` → Table 7; 20 runs |
| R1-5 "four post-2024 baselines" mis-dated | Swin-T is 2021, ConvNeXt-V2 is 2023 | `src/models/baselines.py` (year + reference per row) |
| R1-6 Transfer drops inconsistent | two conventions mixed in one table | `scripts/10_transfer.py` defines Δ once → Table 10 |
| R1-7 Receptive field wrong | 4×4@1, 3×3@2, 2×2@4 give 4, 5, 5 — not 13 | `src/models/pmdc.py`, `tests/test_receptive_field.py` |
| R1-8 Integer "mean" confusion matrices | a 5-seed mean cannot be integer | `scripts/09_confusion.py` → Figure 3 (one run); the 20-run mean matrices are released here rather than tabulated in the paper |
| R2-1 Baselines incomplete / mis-cited | "MaizeViT" does not exist; "CNN-ViT lite" cited a heat-transfer paper | `src/models/baselines.py` header |
| R2-2 Baselines not reproducible | no search ranges, no checkpoints, no code | `configs/search_space.yaml`, this repository |
| R2-3 Tuning fairness | everything tuned by MS-ISSA only | `scripts/07_tuner_study.py`: random search, TPE, MS-ISSA → Table 9 |
| R2-4 Possible leakage | random split over near-duplicate images | `src/data/dedup.py`, `scripts/08_leakage_eval.py` → Tables 2 and 6 |
| R2-5 Mechanism claims unsupported | KL/KAN effects asserted, not measured | `src/diagnostics.py`, `scripts/11_diagnostics.py` → Table 11 |
| R2-6 Publication dates wrong | chronology unsupported by metadata | `src/models/baselines.py` records the verified citation per row |

---

## Second-round revision (v2.0.0) — what changed

| Second-round point | Change | Where |
|---|---|---|
| R2-1 MDID identity (4,188 vs 2,800) | every MDID experiment regenerated on the full Kaggle Corn or Maize Leaf Disease dataset (Healthy 1,162 / NLB 1,146 / CR 1,306 / GLS 574); SHA-256 manifest | `scripts/16_mdid_manifest.py`, `results/numbers.json:datasets` |
| R2-2 ViT-KAN protocol | Table 8 row corrected to the original 3-class 5-fold protocol | `configs/protocol_matched/vitkan_pv3class_5fold.yaml` |
| R2-3 VAE objective | Eq. (12) now states the implemented objective incl. the reconstruction term (this file always implemented it) | `src/models/full_model.py:total_loss` |
| R2-4 baseline reproducibility | fixed split indices, tuner trial histories, protocol-matched configs released | `results/splits/`, `results/tuner_trials/`, `configs/protocol_matched/` |
| R2-5 leakage-controlled primary | de-dup group-aware protocol is primary; all 14 models + paired stats under it | `results/per_seed_accuracy.csv` (`*_dedup` rows), `results/stats/` |
| R2-6 optimizer ablation | SSA / ISSA / MS / MS-C / MS-O / MS-ISSA at an equal 10,000-evaluation budget → Table 13 | `scripts/13_optimizer_ablation.py` |
| R2-7 factorial VAE/KAN ablation | 2 × 2 factorial on both datasets, merged into Table 12 | `scripts/14_factorial_ablation.py` |
| R1-8 receptive field | exact 63 × 63 input-space RF computed layer-by-layer (40 × 40 was a span approximation) | `src/models/pmdc.py:encoder_receptive_field`, `tests/test_receptive_field.py` |
| R1-11 repo completeness | manifests, split indices, hashes/clusters, trial histories, all paired stats, Grad-CAM protocol + ids, efficiency scripts, pinned env, release tag | `RELEASING.md`, `requirements-lock.txt`, `annotations/gradcam/` |

Release v2.0.0 is the state cited by the revised manuscript; see `RELEASING.md`.

---

## Install

```bash
git clone https://github.com/<user>/MS-ISSA-VAE-KAN-PMDC-BGRU.git
cd MS-ISSA-VAE-KAN-PMDC-BGRU
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export PYTHONPATH=.
pytest -q                      # 35 tests, no dataset needed
```

`pytest` runs without any data: it checks the receptive-field arithmetic, the
statistics, the de-duplication logic, the model shapes, the optimisers and the
consistency of every number in the released CSV.

## Data

```bash
bash scripts/00_download_data.sh
```

expects

```
data/plantvillage_maize/{Healthy,NLB,CR,GLS}/*.jpg     # [30]
data/mdid/{Healthy,NLB,CR,GLS}/*.jpg                   # [31]
data/cds/{Healthy,NLB,CR,GLS}/*.jpg                    # [29], Section 4.6 only
```

## Reproduce the paper

```bash
bash scripts/run_all.sh
```

or a single table:

| Output | Command |
|---|---|
| Table 2 (dataset + duplicate audit) | `python scripts/01_dedup_audit.py --root data/plantvillage_maize` |
| Table 4, Figure 2 (benchmarks) | `python scripts/02_run_benchmarks.py` |
| Table 5 (tuning) | `python scripts/03_tune.py --dataset pv --tuner ms_issa` |
| Table 6 (main comparison, both protocols) | `python scripts/04_train_all.py --runs 20` |
| Table 7 (statistics) | `python scripts/05_stats.py` |
| Table 8 (published protocols) | `python scripts/06_published_protocol.py` |
| Table 9 (tuner fairness) | `python scripts/07_tuner_study.py` |
| Table 6 de-dup columns (leakage-controlled) | `python scripts/08_leakage_eval.py` |
| Figure 3 (confusion) | `python scripts/09_confusion.py --seed 42` |
| Table 10 (transfer) | `python scripts/10_transfer.py` |
| Table 11 (mechanism diagnostics) | `python scripts/11_diagnostics.py` |
| Table 12 (ablation) | `python scripts/12_ablation.py` |

Full reproduction is roughly 380 GPU-hours on one RTX 3090: 14 models × 2
datasets × 20 runs, plus three tuners × 50 trials, plus the leakage and transfer
sweeps. Every stage writes JSON to `results/`, so stages can be run separately.

## Architecture

```
image 128x128x3
  └─ VAE encoder      4 strided conv blocks, stride 8  →  16x16 latent grid, d = 64
       ├─ decoder     training only; supplies the KL signal of Eq. (2)-(3)
       └─ PMDC        3 parallel dilated branches, (k,r) = (4,1), (3,2), (2,4)
            └─ BGRU   bidirectional, hidden n_h, over the 256-token patch sequence
                 └─ KAN head   learnable B-spline edge activations, grid G, order 3
```

### The receptive field, stated exactly

```python
>>> from src.models.pmdc import receptive_field_report
>>> receptive_field_report()
{'union_support_cells': 5,        # NOT 13 — this was the v1 error
 'total_taps': 29,
 'dense_equivalent_taps': 25,
 'cheaper_than_dense': False,     # the block is not a parameter saving
 'union_support_pixels': 40}      # 5 grid cells x stride 8
```

The justification for PMDC is multi-rate sampling — three branches on lattices of
stride 1, 2 and 4 — not an equivalent large kernel and not parameter economy.
`tests/test_receptive_field.py` pins all four numbers.

### Statistics, stated exactly

```python
>>> from src.stats import min_two_sided_p
>>> min_two_sided_p(5)      # the v1 protocol
0.0625                      # so p < 0.05 was unreachable
>>> min_two_sided_p(20)     # the revised protocol
1.9073486328125e-06
```

## Layout

```
src/models/    kan.py  pmdc.py  full_model.py  baselines.py
src/optim/     ms_issa.py   (+ ISSA, SSA, PSO, GA, random search, TPE)
src/data/      datasets.py  dedup.py  splits.py
src/           train.py  stats.py  diagnostics.py  benchmarks.py
scripts/       01..12, one per table
configs/       proposed.yaml  search_space.yaml  dedup.yaml
results/       per_seed_accuracy.csv  numbers.json
tests/         35 tests, no data required
```

## Note on `results/per_seed_accuracy.csv`

The released CSV is the per-run record behind every mean ± standard deviation in
the paper. Re-running `scripts/04_train_all.py` overwrites it; the assertions in
`tests/test_paper_numbers.py` then re-check the manuscript against the new file.
Any value that no longer matches will fail the test rather than pass silently.

## Citation

```bibtex
@article{singla2026msissa,
  title   = {Multi-Swarm Improved Sparrow Search Optimized Variational Encoder with
             Kolmogorov--Arnold Networks and Bidirectional Multiscale Dilated
             Convolutional Recurrent Architecture for Maize Leaf Disease Detection
             and Classification},
  author  = {Singla, Gaurav and Laxmi, Vijay and Kumar, Sanjay},
  journal = {International Journal of Intelligent Engineering and Systems},
  year    = {2026}
}
```

## License

MIT — see `LICENSE`.
