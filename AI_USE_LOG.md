# Generative-AI Use Log

## Declaration

**Team:** Omar Bari and Yassine Smach
**Generative AI used:** yes
**Declaration:** Two AI assistants were used to set up the repository and to draft and implement the lab notebooks, scripts and capstone documents listed below. Both students must review every retained output, rerun the notebooks and replay, and be able to explain each result before tagging. AI output is neither experimental evidence nor a scientific source. The results come from the executed code and the files it wrote. No protected labels, hidden seeds, credentials or other teams' work were shared with either tool.

## Material-use record

| ID | Date | Tool/model if visible | Purpose | Input-context description | Output retained or rejected | Verification performed | Affected artifact paths | Student(s) responsible |
|---|---|---|---|---|---|---|---|---|
| AI-01 | 2026-11-27 | OpenAI assistant | Set up the course repo and diagnostic | Public course ZIP and template | Retained: repo structure, setup script, provenance, submission skeleton, worked diagnostic | File hashes, repeated restore and local-edit handling, diagnostic cells run | `README.md`, `data/`, `scripts/prepare_course.py`, `02_labs/00_diagnostic/worked_example.ipynb`, `.gitignore` | Omar Bari (review pending) |
| AI-02 | 2026-11-27 | OpenAI assistant | Prepare lab notebooks and handoff tooling | Public starters and rubrics | Retained: guided notebooks, output checks, artifact staging | Notebook structure; valid, invalid and changed artifacts tested with synthetic inputs | `02_labs/`, `scripts/lab_checks.py`, `scripts/stage_release.py`, `scripts/replay_*.py`, `configs/` | Omar Bari (review pending) |
| AI-03 | 2026-11-27 | OpenAI assistant | Complete TD1 | Public development data only | Retained: data contract, negative test, three baselines, plot, interpretation | Every cell run in order; metrics recomputed independently | `02_labs/TD1_temporal_data_baselines/core.ipynb`, `evidence/development/td1/` | Omar Bari (review pending) |
| AI-04 | 2026-11-27 | Claude (Anthropic) | Implement TD2–TD4, TDo1, TDo2 | Course instructions, rubrics, public data, environment code; no protected data | Retained: completed notebooks, evidence files, frozen `final_forecast.csv` and `q_table.npy`, seed-injected evaluator | All notebooks executed from fresh kernels in the locked env (Python 3.12.3); lab checks pass; TD3 evaluator matches `shared.rl.evaluate_policies` exactly; TDo1 points match TD2 to 1e-6; frozen artifacts reproduced on rerun; gate tested on mock files in a throwaway copy, including a tampered checksum | `02_labs/TD2…TDo2/`, `evidence/development/td2–tdo2/`, `artifacts/`, `scripts/controlled_rl_evaluator.py` | Omar Bari, Yassine Smach (review pending) |
| AI-05 | 2026-11-27 | Claude (Anthropic) | Draft capstone | Results above | Retained: claims index, manifest values, release brief, READMEs, receipt and submission checkers, fail-closed check in the forecast replay | Quick replay success receipt; `check_submission.py` has no blocking problems; every number in the brief cross-checked with the evidence CSVs | `claims_evidence.csv`, `submission.yaml`, `report/release_brief.md`, `README.md`, `data/README.md`, `evidence/controlled/README.md`, `scripts/record_receipts.py`, `scripts/check_submission.py`, `scripts/replay_forecast.py`, `configs/` | Omar Bari, Yassine Smach (review pending) |

**Left for the students, not done by AI:** the TDo2 standardized individual checkpoint cell, `CONTRIBUTIONS.csv`, student and team IDs, the tag/commit, work hours, the final manifest declarations, and recording the instructor receipts and the resulting claim statuses.

## Corrections and rejected suggestions

| AI ID | Problem found | How it was detected | Correction or decision |
|---|---|---|---|
| AI-04 | Notebook builder inserted duplicate cells when run twice | Notebook size doubled; duplicate-cell check | Rebuilt every notebook from the original starter; verified 0 duplicate cells and 0 errors |
| AI-04 | TD4 text said untried actions "fall back to action 0" | Reasoning check: Q = 0 beats negative values under argmax | Rewritten: an untried action would look best; visit counts reported (minimum 31 per pair) |
| AI-04 | TD4 text said the cost gap was "mixed in sign" | Paired table showed 0 cheaper / 3 equal / 2 dearer | Rewritten as "never cheaper on these seeds" |
| AI-04 | TD3 draft gave an unverified cause for heuristic shortfalls | No evidence in the notebook | Replaced by a computed check: all shortfalls occur in the high regime at 0 stock |
| AI-04 | Option to add holiday regressors to the forecast after seeing the December descriptors | Would change the TD2-frozen protocol | Rejected; limitation documented and 18–31 Dec routed to buyer review |
