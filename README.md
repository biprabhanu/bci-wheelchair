# Shared Control for a Brain-Controlled Wheelchair

**How much control should the user get, and how much should an autopilot take, so that the wheelchair still reaches its goal safely?**

A person imagines a movement (left hand, right hand, feet or tongue). An EEG decoder turns that into a driving command, but the decoder is slow and wrong more than half the time. This project trains the decoder on real EEG from 9 people, drives a simulated wheelchair with it, and compares six ways of sharing control between the user and an autopilot.

> **Scope:** this is a simulation study. It has not been validated for physical or clinical use.

[Full report (PDF)](report/report.pdf) · [Decoder notebook](src/part1_decoder.ipynb) · [Shared-control notebook](src/part2_shared_control.ipynb)

## Contents

- [Key results](#key-results)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Repository structure](#repository-structure)
- [Reproducing the results](#reproducing-the-results)
- [Limitations](#limitations)
- [Data](#data)
- [Authors](#authors)

## Key results

Main comparison: 540 simulated drives per rule (9 subjects × 3 rooms × 20 seeds).

| Sharing rule | Reached goal | Collided | Mean user share (α) |
|---|---|---|---|
| User only | 11.9% | 88.1% | 1.00 |
| Fixed 50/50 blend | 16.1% | 83.9% | 0.50 |
| Confidence only | 31.5% | 68.3% | 0.39 |
| Safety filter | 35.6% | 12.0% | 0.77 |
| **Adaptive (risk-gated)** | **99.6%** | **0.4%** | **0.12** |
| Autopilot only | 100.0% | 0.0% | 0.00 |

Drives that neither reached the goal nor collided ran out of time.

- **Adaptive sharing works for every subject.** It reached the goal in at least 98% of drives for each of the 9 people, including one whose decoder performed below chance.
- **It is not better than the autopilot alone.** The difference in success is −0.004 (95% CI −0.009 to 0.000). What it adds is keeping the user involved, with about 12% of the control.
- **Risk matters more than confidence.** Removing the risk term cuts adaptive success from 99.6% to 79.6%.
- **Delay limits how much control the user can have.** In the point-mass model, full user control is stable only up to a 0.529 s delay. Below a user share of 0.441, the loop is stable for any delay.

![Success rate by subject and by decoder quality](results/part2/figures/14_s6_success_vs_kappa.png)

*Success with adaptive sharing stays high however good or bad the decoder is.*

![Paths taken by the six sharing rules through a doorway](results/part2/figures/12_s6_six_paths_doorway.png)

*One example drive: the same user, room and random seed under all six rules.*

## How it works

```mermaid
flowchart LR
    A[EEG signals] --> B[Decoder<br/>CSP + LDA, calibrated]
    B -->|user command| D[Shared control<br/>picks user share α]
    B -->|confidence c| D
    C[Autopilot] -->|safe command| D
    R[Collision risk r] --> D
    D --> W[Simulated wheelchair]
```

The two commands are blended as

```
u = α · u_user + (1 − α) · u_autopilot
```

The adaptive rule sets **α = c (1 − r)**. The user gets more control when the decoder is confident (*c* is high) and less when a collision is close (*r* is high).

| Part | Notebook | What it does |
|---|---|---|
| 1. Decoder | [`part1_decoder.ipynb`](src/part1_decoder.ipynb) | Trains and tests the EEG decoder on 9 subjects, and measures accuracy, calibration and latency |
| 2. Shared control | [`part2_shared_control.ipynb`](src/part2_shared_control.ipynb) | Simulates the wheelchair, compares the six sharing rules, and derives and checks the delay stability boundary |

![Stability boundary: user share against loop delay](results/part2/figures/17_s7_stability_boundary.png)

*The stability formula (line) agrees with direct simulation (dots).*

## Getting started

**You need:** Python 3.12 or 3.13 (tested on 3.13), and an internet connection for the first run of Part 1.

**1. Clone the repository**

```bash
git clone https://github.com/biprabhanu/bci-wheelchair.git
cd bci-wheelchair
```

**2. Install the packages**

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**3. Run the notebooks in order** (Part 2 reads a file that Part 1 writes)

```bash
# Part 1: about 5–10 minutes, plus a 750 MB download the first time
jupyter nbconvert --to notebook --execute --inplace src/part1_decoder.ipynb --ExecutePreprocessor.timeout=-1

# Part 2: about 1 minute, no download
jupyter nbconvert --to notebook --execute --inplace src/part2_shared_control.ipynb --ExecutePreprocessor.timeout=-1
```

If MOABB asks to confirm the download location (`~/mne_data`), answer yes.

You can also run `jupyter notebook`, open the files in `src/`, and run all cells from top to bottom. To get only the Part 1 numbers without Jupyter, run `python -m src.evaluate`.

## Repository structure

```
bci-wheelchair/
├── src/
│   ├── part1_decoder.ipynb          Part 1 (run first)
│   ├── part2_shared_control.ipynb   Part 2 (run second)
│   ├── evaluate.py                  Part 1 numbers without Jupyter
│   └── decoder/
│       ├── data.py                  loads the EEG, 8–30 Hz filter, epochs
│       ├── pipeline.py              CSP + LDA, Platt calibration
│       └── metrics.py               calibration error, reliability curve, latency
├── data/                            notes on the dataset (EEG is downloaded, not stored)
├── results/
│   ├── part1/                       per-subject summary, decoder traces, 6 figures
│   └── part2/                       drive log, 11 tables, 17 figures
├── logs/                            run logs and the 9 trained decoders
├── report/                          full report (PDF and LaTeX source)
└── requirements.txt                 exact package versions
```

`results/` and `logs/` already hold the output of a full run. Running the notebooks again overwrites them with identical or near-identical values.

## Reproducing the results

After a run, compare `logs/part1_run.log` and `logs/part2_run.log` with these values.

<details>
<summary><b>Part 1: decoder</b></summary>

| Quantity | Value | File |
|---|---|---|
| Mean calibrated accuracy (chance = 0.25) | 0.443 | `results/part1/summary_by_subject.csv` |
| Mean Cohen's kappa | 0.258 | `results/part1/summary_by_subject.csv` |
| Mean ECE, calibrated | 0.096 | `results/part1/summary_by_subject.csv` |
| Mean ECE, raw (as the report defines it) | 0.196 | `logs/part1_run.log` |

</details>

<details>
<summary><b>Part 2: shared control</b></summary>

Tables are in `results/part2/tables/`.

| Quantity | Value | File |
|---|---|---|
| Success, user only | 0.119 | `headline_main.csv` |
| Success, autopilot only | 1.000 | `headline_main.csv` |
| Success, adaptive | 0.996 | `headline_main.csv` |
| Mean user share, adaptive | 0.118 | `headline_main.csv` |
| Adaptive minus user only (95% CI) | 0.878 [0.791, 0.957] | `paired_subject_level.csv` |
| Subjects with significant error bursts | 0 of 9 | `logs/part2_run.log` |
| Pooled confidence AUC | 0.676 | `logs/part2_run.log` |

</details>

<details>
<summary><b>Part 2: stability</b></summary>

| Quantity | Value | File |
|---|---|---|
| LQR gains K1, K2 | 3.162, 1.885 | `logs/part2_run.log` |
| Largest stable delay at α = 1 | 0.529 s | `results/part2/tables/tau_max_formula_vs_simulation.csv` |
| Stable for any delay below α* | 0.441 | `logs/part2_run.log` |
| Heading loop: α*, largest stable delay at α = 1 | 0.613, 0.647 s | `logs/part2_run.log` |
| Formula against direct simulation | relative error below 1e-5 | `results/part2/tables/tau_max_formula_vs_simulation.csv` |

</details>

<details>
<summary><b>Notes on reproducibility</b></summary>

- **Saved drive log.** All experiments together are 32,400 simulated drives, which took hours, so Part 2 reads them from `results/part2/episodes.csv`. To check that log, Section 6.4 of the notebook simulates 72 drives again from scratch. All 72 should give the same outcome, time and decisions.
- **Two raw ECE values.** 0.162 scores the raw confidence against the raw prediction. 0.196 scores it against the calibrated prediction, which is what the wheelchair uses and what the report quotes.
- **Different computers.** Decoder numbers should match exactly. Continuous simulation values may differ in about the 9th significant digit.
- **MATLAB check.** The report also includes a separate MATLAB check of the stability boundary. It is not part of this run; Part 2, Section 7 reproduces the Python results it confirms.
- **Random seeds** are fixed: 20260901 for the decoder and 0–19 for the simulation.

</details>

## Limitations

- **Simulation only:** the EEG is real, but the wheelchair, rooms and user behaviour are simulated.
- **Simple user model:** the simulated user steers straight at the goal and does not avoid obstacles, which partly explains the low user-only success rate.
- **Small sample:** the decoder is tested on 9 subjects from one public dataset.

## Data

[BCI Competition IV, Dataset 2a](https://www.bbci.de/competition/iv/download): 9 subjects, 22 EEG channels and 4 imagined movements. It is downloaded automatically through [MOABB](https://moabb.neurotechx.com/). See [`data/README.md`](data/README.md) for details.

If you use the data, cite Tangermann et al., "Review of the BCI Competition IV", *Frontiers in Neuroscience*, 2012.

## Authors

- **Pragyan Mohanty**: author
- **Bipra Bhanu Mohanty**, IIT Bombay ([@biprabhanu](https://github.com/biprabhanu)): contributor (project idea, background reading and report)
