# Do AI Agents Really Need Specialized Roles?

**Companion paper** · [Beyond Division of Labor: How Roles Shape Feedback and Recovery in Multi-Agent Systems](https://arxiv.org/abs/2611.03931) · arXiv preprint, 2026

[![Project page](https://img.shields.io/badge/Project-Page-1f6f8b)](https://chihhsuan-yang.github.io/AAMAS2027-AgentProtocols/)
[![Paper](https://img.shields.io/badge/Paper-PDF-333333)](https://chihhsuan-yang.github.io/AAMAS2027-AgentProtocols/paper.pdf)
[![Supplement](https://img.shields.io/badge/Supplement-PDF-333333)](https://chihhsuan-yang.github.io/AAMAS2027-AgentProtocols/supplement.pdf)
[![HF dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-AAMAS2027--Roles-ffcc4d)](https://huggingface.co/datasets/AgentsSci/AAMAS2027-Roles)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

Chih-Hsuan Yang¹\*, Xinyang Li²\*, Rajeev Thakur¹, Feng Yan²<br>
¹ Argonne National Laboratory, Lemont, IL, USA  ·  ² University of Houston, Houston, TX, USA<br>
\* Equal contribution

---

Who should decide when a team of LLM agents submits an answer? This repository compares planner, executor and reviewer instructions with a shared prompt for all three agents. Removing role instructions largely erased the division of work while preserving observed first-pass accuracy. After an incorrect first answer, the role-free team recovered more often in all five tested model–benchmark settings when both teams could receive external feedback. That recovery comparison was exploratory.

Use the released analyses to compare submitted answers, delivered verdicts and repairs under a matched call budget. [Reproduce the tables offline](#reproducing-the-paper), [map a figure to its source](docs/reproduction/paper_artifact_matrix.md) or [cite the paper](#citation).

![Figure 2 of the paper. (A) First-pass accuracy is about equal with and without roles. (B) Recovery after a failed first answer is highest for the role-free team with feedback in all five actor–benchmark cells. (C) For gemma-4 on Omni-MATH, the role-structured team spends most of its six-cycle budget on internal cycles that never submit; forcing a submission every cycle reverses this.](docs/assets/fig1_main.png)

## Key finding

In the exploratory comparison where both teams receive feedback, on Omni-MATH
with gemma-4-31B-it the role-free team recovers **0.609** of its failed first
answers against **0.222** for the role-structured team. Of the 236 problems
both teams first answer wrongly, **89 are recovered only without roles and 4
only with them** (exact McNemar *p* = 6.2×10⁻²²), and final accuracy rises
from **0.846 to 0.921**.

The difference tracks the submission gate. Per failed trajectory, the
role-structured team submits **1.27** times against **3.20**, and 84 of its
316 failed trajectories never submit at all. Matched on the number of
evaluator verdicts (post hoc), the pooled difference is **+0.009**, 95% CI
[−0.014, +0.033], which does not distinguish the two teams.

In a separate exploratory intervention, run only for gemma-4 on 400 Omni-MATH
problems, the role prompts are kept byte for byte but a submission is forced
every cycle: the role-structured team's recovery rises from **0.198 to
0.613**, against 0.549 for the role-free team with feedback on the same
problems. This run is not part of the five-cell comparison above.

## Conditions

All conditions share three agents and one evaluator, the order
Planner → Executor → Reviewer, a grid of six deliberation cycles
(3 outer × 2 inner), a budget of 30 actor and 6 evaluator calls, temperature 0,
`max_tokens` 8192, one pinned vLLM server, and `gpt-oss-120b` as the
evaluator. A PASS ends the trajectory; a FAIL returns a verdict and a repair
hint.

| Condition | Prompts | Where FAIL feedback enters | Who approves submission | Code |
|---|---|---|---|:--:|
| **Role-structured** (RS) | Planner, Executor and Reviewer prompts | each role's advice slot | Reviewer | `A` |
| **Role-free, with feedback** (RF) — *main comparison* | one byte-identical generic prompt for all three agents | `[Evaluator]` entry after the shared history | third agent (`[Agree]`) | `Bf` |
| **Role-free, feedback withheld** (RF⁻) — *diagnostic* | same generic prompt | nowhere | third agent (`[Agree]`) | `B` |
| **Structurally enforced** | typed JSON contracts; the Planner schema has no answer field | each role's advice slot | Reviewer (`accept` promotes the Executor's answer) | `C` |
| **Context-restored enforced** | as enforced, plus the shared history | each role's advice slot | Reviewer | `Cp` |
| **Forced submission** — *exploratory* | RS prompts, byte for byte | each role's advice slot | none: submitted every cycle | `Afs` |

![Figure 1 of the paper: one deliberation cycle and where the FAIL feedback enters in each condition.](docs/assets/fig_pipeline.png)

**Actors:** `google/gemma-4-31B-it`, `openai/gpt-oss-120b`,
`meta-llama/Llama-3.3-70B-Instruct`. One model plays all three agents.
**Benchmarks:** Omni-MATH (1,600 problems sampled from 4,181; 400 for
Llama-3.3) and the complete 574-problem text-only free-response slice of
SciBench.

## Scope

| Cell | gemma-4 | gpt-oss | Llama-3.3 |
|---|:--:|:--:|:--:|
| Omni-MATH: RS, RF, RF⁻, enforced | 1,600 | 1,600 | 400 |
| Omni-MATH: context-restored enforced | 400 | 400 | — |
| Omni-MATH: forced submission | 400 | — | — |
| SciBench: RS, RF, RF⁻ | 574 | 574 | — |

The role-structured versus feedback-withheld comparison was preregistered as
a secondary, exploratory analysis. The feedback-enabled control was added
after the frozen campaign, with its design recorded before its data were
collected. The recovery comparison using that control is exploratory
(§4.1 and §5.2). The preregistered primary endpoint is null and is
reported in the supplement.
The evaluator, `gpt-oss-120b`, is also one of the actors. Each cell is one
realized run at temperature 0. The two gemma-4 RF cells were run twice, and
gemma-4's RS cell was re-run on 400 problems as a drift check; both are in
the supplement.

## Reproducing the paper

With Python 3.13 installed:

```bash
git clone https://github.com/ChihHsuan-Yang/AAMAS2027-AgentProtocols.git
cd AAMAS2027-AgentProtocols
make setup
make smoke
```

`make smoke` runs the feedback-delivery and forced-submission tests, then regenerates Table 2 and Tables S3–S6 from the committed intermediates. It runs on CPU without trajectory downloads or model calls. For Table 2, the Gemma-4 / Omni-MATH row should give recovery of 0.222 with roles and 0.609 without roles when both teams receive feedback.

| To reproduce | Command or guide |
|---|---|
| Figures from the committed intermediates | `make figures` (downloads the figure font on first use) |
| Intermediate values and tables from the released trajectories | `make data numbers tables` (downloads and verifies pinned inputs) |
| A fresh inference run | [Runner setup, dry run and example commands](docs/REPRODUCIBILITY.md#level-c-re-run-inference) |
| An individual table or figure | [Figure-to-data and command map](docs/reproduction/paper_artifact_matrix.md) |

[Full setup, expected outputs, and pinned inputs](docs/REPRODUCIBILITY.md) · [Table denominators and scoring rules](paper/tables/README.md)

## What is released

- **Every trajectory** behind the paper, sha256-manifested: 11,600 frozen
  Omni-MATH and 2,296 frozen SciBench trajectories, with role messages,
  evaluator calls and enforcement events; the RF condition in all five cells
  (4,748), the gemma-4 RS re-run (400) and the forced-submission run (400); and
  the second gemma-4 RF run with its RS re-run (2,574). In 18 rows the `error`
  field held a response page returned by the inference gateway; the public
  files replace it with a fixed marker
  ([`scripts/redact_release.py`](scripts/redact_release.py)). No analysis reads
  that text, so every number is unchanged, and each manifest records the hash
  of the original file under `redacted_from_sha256`.
- **Prompts, schemas and run configurations** for every condition, including
  the domain-adapted SciBench prompts.
- **The collapse adjudication**: frozen rubric, sample, and verdicts
  ([`adjudication/`](adjudication/)).
- **The analysis code** that computes every number, the intermediate files it
  writes (`analysis/out/`), and the generators for every table and figure.
- **The LaTeX source** of the preprint, with every table and figure as generated.

## What is not released

- **SciBench problem text and answers.** Trajectory rows carry `problem_uid`,
  which joins to the public SciBench release. (The Omni-MATH-2 sample's text
  and reference answers are in the problem manifests; see [`NOTICE`](NOTICE).)
- **Token counts and cost.** They were never recorded; every budget in the
  paper is in calls and cycles.
- **Model weights.** All three actors are third-party open-weight models.
- **Repeated stochastic runs.** One realized trajectory per problem and cell,
  except the two gemma-4 RF cells.

## Related research

[Precise but Uncoupled](https://chihhsuan-yang.github.io/NeurIPS26_Precise-but-Uncoupled/) asks whether a solver acts on a useful critique. Here, the submission decision determines whether the team can obtain an external verdict in the first place. [Explore the four-paper research agenda](https://chihhsuan-yang.github.io/projects/#agent-design).

## Citation

[Download BibTeX](https://chihhsuan-yang.github.io/AAMAS2027-AgentProtocols/citation.bib) · [Citation File Format](CITATION.cff)

```bibtex
@misc{yang2026beyond,
    title = {Beyond Division of Labor: How Roles Shape Feedback and Recovery in Multi-Agent Systems},
    author = {Yang, Chih-Hsuan and Li, Xinyang and Thakur, Rajeev and Yan, Feng},
    year = {2026},
    eprint = {2611.03931},
    archivePrefix = {arXiv},
    doi = {10.48550/arXiv.2611.03931},
    url = {https://arxiv.org/abs/2611.03931}
}
```

## Acknowledgments

This research used resources of the Argonne Leadership Computing Facility, a
U.S. Department of Energy (DOE) Office of Science user facility at Argonne
National Laboratory (ANL) operated under Contract No. DE-AC02-06CH11357. The
work was also supported under the same contract by the DOE Office of Science's
Advanced Scientific Computing Research Program and by Laboratory Directed
Research and Development (LDRD) funding from ANL, provided by the Director,
DOE Office of Science. The work of the University of Houston coauthors was
supported in part by the National Science Foundation under grants
CAREER-2305491 and CNS-2504762.

We thank the authors of Omni-MATH and SciBench, whose benchmarks this study
measures against.

## License

Code and documentation in this repository are released under the [MIT License](LICENSE).
The [dataset](https://huggingface.co/datasets/AgentsSci/AAMAS2027-Roles) is not
covered by this licence; it keeps per-source terms, set out in its `LICENSES/`
folder: our derived material and the Omni-MATH-2 content are Apache-2.0, the
SciBench content is MIT, and model-generated text follows the model providers'
terms. Upstream benchmark content in this repository keeps its original terms;
see [`NOTICE`](NOTICE).

## Contact

Chih-Hsuan (Bella) Yang — bellayang@anl.gov
