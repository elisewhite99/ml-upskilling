# Curriculum

About 30 weeks at 30–60 minutes per weekday. Lesson IDs are `wXX-dY` (week, day 1–5 = Mon–Fri). Pace is flexible: lessons follow my last completed lesson in `PROGRESS.md`, not the calendar.

**Goal:** be a strong candidate for roles like Isomorphic Labs' *Research Scientist, Quantum Chemistry and ML*, then grow towards pure ML research roles.

## Phase 1 — Foundations (weeks 1–6)

| Week | Topic | Key resources |
|---|---|---|
| 1 | Python/NumPy refresher, PyTorch tensors and autograd | PyTorch tutorials |
| 2 | Maths for ML: linear algebra, gradients, chain rule | 3Blue1Brown, *Mathematics for ML* (Deisenroth) |
| 3 | Backpropagation from scratch (micrograd) | Karpathy, *Zero to Hero* ep. 1 |
| 4 | MLPs, training loops, optimisers, regularisation | Karpathy ep. 2–4 |
| 5 | Probability, loss functions, likelihood, bias–variance | *Probabilistic ML* (Murphy) selected chapters |
| 6 | Baselines done right: fingerprints + RF/XGBoost, scaffold and time splits, metrics | scikit-learn, RDKit, TDC |

## Phase 2 — Deep learning core (weeks 7–11)

| Week | Topic | Key resources |
|---|---|---|
| 7 | Embeddings, CNNs, inductive biases | *Understanding Deep Learning* (Prince) |
| 8 | Attention and sequence models | Prince ch. 12, Karpathy ep. 5 |
| 9 | Transformers from scratch (nanoGPT) | Karpathy, *Let's build GPT* |
| 10 | Training in practice: GPUs, mixed precision, experiment tracking | Weights & Biases / MLflow |
| 11 | Generative models: VAEs, flow matching, diffusion | Prince ch. 17–18 |

## Phase 3 — Molecular and structural ML (weeks 12–18)

| Week | Topic | Key resources |
|---|---|---|
| 12 | Graph neural networks and message passing | PyTorch Geometric, Gilmer et al. 2017 (MPNN) |
| 13 | Molecular property prediction (Chemprop); **start capstone** | Chemprop, Polaris benchmarks |
| 14 | Geometric DL and equivariance (EGNN, e3nn) | Bronstein et al. *Geometric DL*, Satorras et al. 2021 |
| 15 | ML interatomic potentials (MACE, ANI); link to QM/PySCF data | MACE papers, ASE |
| 16 | Diffusion for molecules and docking (DiffDock) | Corso et al. 2023 |
| 17 | Protein language models (ESM) | Lin et al. 2023 (ESM-2) |
| 18 | Co-folding: AlphaFold 3, Boltz | Abramson et al. 2024; Boltz-1/2 papers |

## Phase 4 — Uncertainty, active learning, evaluation (weeks 19–21)

| Week | Topic | Key resources |
|---|---|---|
| 19 | Uncertainty: ensembles, MC dropout, conformal prediction, calibration | |
| 20 | Gaussian processes and Bayesian optimisation | BoTorch, *GPs for ML* (Rasmussen) |
| 21 | Active learning loops; benchmarking pitfalls and data leakage | Walters' "practical cheminformatics" blog |

## Phase 5 — ML engineering (weeks 22–24)

| Week | Topic | Key resources |
|---|---|---|
| 22 | Clean code, testing (pytest), packaging, GitHub Actions CI | |
| 23 | Docker, cloud GPUs, reproducible environments | |
| 24 | JAX and Flax intro; port an earlier model | JAX docs |

## Phase 6 — LLMs and agents (weeks 25–27)

| Week | Topic | Key resources |
|---|---|---|
| 25 | LLM fundamentals, fine-tuning (LoRA), chemistry LLMs | |
| 26 | Tool use, MCP, agentic workflows for comp chem | Anthropic docs |
| 27 | Evaluating LLM/agent systems | |

## Phase 7 — Portfolio and job readiness (weeks 28–30)

| Week | Topic |
|---|---|
| 28 | Finish capstone; write it up (blog post or preprint) |
| 29 | Map skills to target job adverts; update CV and GitHub profile |
| 30 | Interview prep: ML fundamentals questions, coding practice, research talk |

## Capstone (Thursdays from week 13)

A public-data project that joins my chemistry expertise and ML. For example, an equivariant GNN predicting covalent warhead reactivity, or an ML potential trained on public QM data with uncertainty-driven active learning. Public data only.
