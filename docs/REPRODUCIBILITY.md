# Reproducing the paper

| Level | What it does | Command | Time | Needs |
|---|---|---|---|---|
| **A** | regenerate Table 2, the post-freeze supplement tables and every figure from the committed intermediate files | `make smoke`, `make figures` | ~1 min | CPU; no trajectory download |
| **B** | re-derive every intermediate from the released trajectories and diff it against the committed record; regenerate every table | `make data numbers tables` | minutes | CPU; ~500 MB download |
| **C** | re-run inference | see below | hours | an OpenAI-compatible vLLM endpoint; does **not** reproduce the frozen numbers bit for bit |

The analysis uses seeded bootstraps (`20261008`) and exact McNemar tests for paired binary outcomes. The table targets check regenerated files against the committed tables. Temperature-0 inference can vary between runs. Use the SHA-256-pinned trajectories to reproduce the published values.

### Setup

```bash
git clone https://github.com/ChihHsuan-Yang/AAMAS2027-AgentProtocols.git
cd AAMAS2027-AgentProtocols
make setup                      # .venv with the pinned environment (Python 3.13)
```

Use `make setup PYTHON=/path/to/python3.13` if `python3` is another version.
Every other target runs inside `.venv`; nothing needs activating.

Figures are set in **Libertinus Sans**. `make figures` downloads it once
from the [Libertinus release](https://github.com/alerque/libertinus/releases)
into `.fonts/`; no TeX installation is needed. Run without the font, the
generators fall back to DejaVu Sans, which is wider: labels clip and
`mk_fig_pipeline.py` stops with `table too wide`.

### Level A: regenerate tables and figures from the committed intermediates

```bash
make smoke      # offline tests of the RF and forced-submission prompts (no model calls),
                # then Table 2 and Tables S3-S6 from analysis/out/; fails on any byte difference
make figures    # Figures 1, 2 and S1-S4 into paper/figures/
```

Tables regenerate byte for byte. Figures render pixel-identical to the
committed PDFs (checked at 200 dpi); their PDF bytes differ between runs, so
compare them by rendering, not with `git diff`.

### Level B: re-derive every number from the trajectories

```bash
make data       # download both datasets, find every pinned file by sha256, link it in place
make numbers    # FINAL_TABLES.py, bf_numbers.py (both RF runs), bf_gate.py -> analysis/out/
make tables     # every table, including Table 1 and the frozen-snapshot supplement tables
```

`make data` downloads two Hugging Face datasets: the trajectories
(`AgentsSci/AAMAS2027-Roles`) and the problem set with gold answers
(`AgentsSci/IEEE2026_BigData_MAS-4-Science-Matching`, `data/problems/` and
`data/trajectories/`). [`scripts/place_data.py`](../scripts/place_data.py) then
locates each of the 14 trajectory files by the sha256 recorded in the
committed manifests, whatever its name or folder in the download, and links
it where the analysis reads it. It exits non-zero if anything is missing.
Data already on disk can be placed with
`python3 scripts/place_data.py --source <dir>`.

The trajectory dataset is at **v1.2.0** (Hub tag `v1.2.0`). The download is
checked by hash, not by version: if a later version changed any pinned file,
`make data` would stop instead of running the analysis on different data.

### Main results → command

| Paper item | Result | Generator | Target |
|---|---|---|---|
| Figure 1 | one cycle; feedback route per condition | `mk_fig_pipeline.py` | `make figures` |
| Table 1 | functional collapse per actor | `mk_tables.py` | `make tables` |
| Figure 2 | first pass, recovery, budget use | `mk_fig1_bf.py` | `make figures` |
| Table 2 | RS vs RF in all five cells | `mk_table_main.py` | `make smoke` |

Every supplement table and figure, with its input and data source, is in
[`docs/reproduction/paper_artifact_matrix.md`](reproduction/paper_artifact_matrix.md).

Spot-check the first row of Table 2:

| gemma-4, Omni-MATH | RS | RF |
|---|:--:|:--:|
| recovery | 0.222 | 0.609 |
| recovered only by (paired, *n* = 236) | 4 | 89 |
| final accuracy | 0.846 | 0.921 |
| submissions per failed trajectory | 1.27 | 3.20 |

### Level C: re-run inference

```bash
python3 experiments/runner.py --dry-run --n 2 --arms A,B,Bf,C \
    --out /tmp/dry.jsonl                                          # stub model, zero API calls
bash experiments/run_bf.sh experiments/results/bf                 # post-freeze campaign (RF, RS re-run)
```

`run_bf.sh` takes the actor (`ACTOR`, `TAG`), problem count (`N_OMNI`) and
concurrency (`CONC`) from the environment, and requires
`AAMAS_PROBLEMS_PARQUET` and `AAMAS_AUTH_SCRIPT_DIR` even with `DRY=1`.
The [original feedback-control protocol](../experiments/BF_CONTROL.md) records the planned intervention. For the comparisons reported in the paper, see the [artifact matrix](reproduction/paper_artifact_matrix.md).
The runners call the OpenAI-compatible vLLM gateway used for the paper
(`BASE_URL` in `experiments/runner.py` and `runner_xdomain.py`) with a bearer
token from the helper in `AAMAS_AUTH_SCRIPT_DIR`. To run against your own
server, point `BASE_URL` at it and supply a token helper. Every trajectory
records a `config_version` hash of the prompts, schemas and run constants,
`BASE_URL` included: the code in this repository reproduces the hashes
recorded for the forced-submission run (`1a5f4fe24f242c80`) and the SciBench
RF runs (`d311904cee36c21b`), and a changed endpoint yields a new hash, so
new runs are never pooled with the released ones by accident.

Problem manifests are deterministic and hash-verified
(`experiments/manifest_omnimath2_n1600.json`, `…_n400.json`). Each trajectory
is written as one fsync'd JSONL line; re-running the same command resumes and
skips completed `(problem_uid, arm, actor_model)` triples.

## Reproduction inputs

The reference analysis used code `13f306b84eb5b5e1cfe42d4bb43cfb6acd8f89fc`, Roles dataset revision `449d699969fae4e0f5df2add32497366dd34bb07` (trajectory data identical to `v1.2.0`), and supporting dataset revision `1ffffb31c3cae02627b8a4be973a2b405c28529c`. Compare intermediate results and tables byte-for-byte, and compare the six rendered figure PDFs at 200 dpi.
