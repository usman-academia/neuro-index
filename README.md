# NeuroIndex

**Learning prediction-robust index policies for multicore CPU scheduling.**

An operating system never knows how long a task's next CPU burst will be; it can only predict it.
Size-based policies such as SRPT are excellent when the predictions are accurate and poor when they
are not, while size-oblivious policies such as LAS are the reverse. NeuroIndex learns a single small
priority function that stays close to the best classical policy across many kinds of prediction
error, and is still cheap enough to run inside the kernel.

This repository contains the complete code, raw results and figures behind the accompanying paper
(in preparation).

## Overview

- **Policy.** A learned index policy (LIP) gives every runnable task a priority computed by an
  80-weight neural network (one hidden layer of 8 hard-tanh units) from eight features the OS can
  observe: the predicted size, the CPU time used so far, the time since arrival, the predicted
  remaining time, the overrun past the prediction, a running estimate of recent prediction error,
  whether the task is running, and the load. The *k* tasks with the highest priority run on the *k*
  cores.
- **Training.** CMA-ES optimizes the 80 weights directly on mean response time, measured relative
  to an SRPT oracle, over randomly drawn episodes covering six job-size distributions, noise levels,
  loads, core counts and an OS-like workload with an online burst predictor. There is no reward
  shaping or imitation target.
- **Evaluation.** An event-driven simulator written in C, validated against six exact queueing
  results, compares LIP with 10 baselines (FCFS, RR, CFS, MLFQ, LAS, random order, SJF-E, PSJF-E,
  SRPT-E, SRPT-Bounce) and 4 oracles (SRPT, Gittins, Bayes-Gittins, Gittins-Class). Every scenario
  is run 30 times with common random numbers, and the paired tests are Holm-corrected. Hypotheses were
  fixed before the final runs, and those that failed are reported.
- **Deployment.** An integer-only (Q16.16) version of the priority function, suitable for an eBPF
  `sched_ext` scheduler, takes 36 ns per task and changes mean response time by at most 0.09%
  relative to the floating-point version.

## Key results

*Regret* is a policy's mean response time divided by that of the best baseline for the same
scenario, chosen in hindsight. A regret of 1 matches the best baseline, and **lower is better**.

| Experiment | Measure | LIP | Best baseline |
|---|---|---|---|
| E1: 24 synthetic scenarios (6 size distributions × 4 noise levels) | worst-case regret | **1.056** | 1.062 (PSJF-E) |
| E1 | mean regret | **1.006** | 1.012 (SRPT-B) |
| E2: noise beyond the training range (σ up to 3) | worst-case regret | **1.066** | 1.225 (PSJF-E) |
| E4: OS-like workload, online predictor, training population | regret in 6 settings | **0.845–0.994** | 1 by definition |
| E4b: 8 program populations never seen in training | worst-case / mean regret | **1.564 / 1.026** | 2.017 (SRPT-B) / 1.123 (LAS) |
| E5: combined stress test (unseen bimodal sizes, high load, 16 cores, bursty arrivals) | regret | 1.223 | **1.001** (SRPT-B) |
| E6: 99th-percentile response time, 3 scenarios | ratio to SRPT-B | **0.710–0.984** | 1 |
| E10: same network, CMA-ES vs. PPO | validation score | **1.205** (CMA-ES) | 1.296 (PPO), 1.278 (SRPT-B) |

In short, LIP has the lowest worst-case regret of all policies an OS can run, both with synthetic
predictions and on program populations it has never seen. It is not always the best policy:

- it falls behind at very high load on few cores;
- it fails when noisy predictions still rank jobs correctly (the unseen bimodal sizes of E5);
- its large gains with the online predictor do not carry over reliably to new program
  populations: across the 48 E4b settings it is significantly better than the best baseline in 9
  and significantly worse in 16.

Apart from the prediction itself, no single input feature has an effect larger than the variation
between training seeds. Of the 9 hypotheses fixed before the final runs, 6 are supported
([`results/hypotheses.csv`](results/hypotheses.csv)).

<p align="center">
  <img src="figures/fig_e1_regret.png" width="85%" alt="Worst-case and mean regret of every policy over the 24 synthetic scenarios">
</p>
<p align="center"><em>E1: worst-case (left) and mean (right) regret over 24 synthetic scenarios.
Lower is better.</em></p>

<p align="center">
  <img src="figures/fig_e8_learned_index.png" width="85%" alt="Learned priority as a function of attained service and predicted size">
</p>
<p align="center"><em>E8: the learned priority moves from SRPT-like behavior with accurate predictions to
LAS-like behavior with noisy ones. Darker means the task runs earlier.</em></p>

## Repository structure

```
NeuroIndex/
├── NeuroIndex.ipynb    # all code: C simulator, workloads, policies, training, experiments, figures
├── requirements.txt    # Python dependencies
├── results/            # raw and summarized results of every experiment, trained weights
│   ├── e*_*.csv        # per-run results and summary tables of experiments E0–E11
│   ├── lip_*.npz       # trained weights: LIP (3 seeds), LIP-PPO and the E11 ablations
│   ├── lip_*_curve.csv # training curves
│   ├── summary.json    # headline numbers
│   └── hypotheses.csv  # hypotheses fixed in advance and their outcomes
└── figures/            # all figures (PNG)
```

The notebook also writes some files that are not tracked (see `.gitignore`): the generated C source
and compiled library (`build/`), cached Gittins lookup tables (`results/tables/`), PDF figures, and
LaTeX tables and numbers for the paper (`paper/`).

## Getting started

### Requirements

- Linux or macOS (on Windows, use WSL). The notebook uses `fork`-based multiprocessing.
- Python 3.11
- `gcc` (the simulator is compiled from C on the first run)

### Installation

```bash
git clone https://github.com/usman-academia/NeuroIndex.git
cd NeuroIndex
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cpu
```

PyTorch is only used for the PPO baseline, and the CPU build is sufficient.

### Running

Open `NeuroIndex.ipynb` in Jupyter or VS Code and run all cells, or run it headless:

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 NeuroIndex.ipynb
```

Results are cached in `results/`. Because the full results are included, a run reuses them and
rebuilds every table and figure in a few minutes. The following environment variables change this
behavior:

| Variable | Effect |
|---|---|
| `NEUROINDEX_FORCE=1` | Recompute everything from scratch (about 1 h 45 min on 8 cores of an AMD Ryzen 5 7535HS; most of it is training). |
| `NEUROINDEX_QUICK=1` | Short smoke test (about 10 minutes) that writes to `results_quick/` and `figures_quick/`. Its numbers are not results. |
| `NEUROINDEX_WORKERS=n` | Number of worker processes (default: up to 8). |

All randomness is seeded, and the seed ranges for test, validation, training and table construction
do not overlap.

### Optional: real-trace experiment (E12)

The notebook includes an experiment on the Azure Functions 2021 invocation trace (Zhang et al.,
SOSP 2021; CC-BY 4.0), which is not part of the reported results. Download the trace from the
[Azure Public Dataset](https://github.com/Azure/AzurePublicDataset) and either place
`AzureFunctionsInvocationTraceForTwoWeeksJan2021.txt` in `data/raw/azure2021/`, or point
`NEUROINDEX_TRACE` to the file. Without the trace, the experiment is skipped.

## Limitations

All results come from simulation. The simulator models preemption, scheduler ticks and
context-switch costs, but not caches, NUMA, per-core run queues, load balancing or I/O.
A `sched_ext` implementation is sketched in the paper but not yet evaluated in a real kernel.

## Citation

The paper describing this work is in preparation. Until it is available, please cite this repository
(GitHub's *Cite this repository* button uses [`CITATION.cff`](CITATION.cff)).

## License

Released under the [MIT License](LICENSE).

## Contact

Muhammad Usman Khan, Department of Computing, Institute of Space Technology, Islamabad, Pakistan
(usmankhan@ist.edu.pk).
