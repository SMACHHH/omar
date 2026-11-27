# Advanced Machine Learning · ESILV

Omar Bari and Yassine Smach · Forecasting daily demand and evaluating an inventory policy.

The project uses a fictional campus shop planning orders for one snack item. The forecast supports a 28-day purchasing plan for 4–31 December 2026. A separate inventory simulation tests whether a learned ordering policy can control cost while maintaining service. Both exercises use synthetic course inputs, and the two strands are **not** integrated.

## Status

| Session | Status | Key result (development unless stated) |
|---|---|---|
| [TD1](02_labs/TD1_temporal_data_baselines/core.ipynb) | done | seasonal naive best on the 28-day public block (MAE 9.61) |
| [TD2](02_labs/TD2_rolling_origin_models/core.ipynb) | done | mean MAE: SARIMA 6.14, ETS 6.17, seasonal naive 7.29; SARIMA frozen for release |
| [TD3](02_labs/TD3_mdp_reward_baselines/core.ipynb) | done | reorder 41.2 cost / 0.992 fill vs random 88.2 / 0.818 |
| [TD4](02_labs/TD4_tabular_q_learning/core.ipynb) | done | frozen Q-table ≈ reorder rule; dev cost 42.78 vs 42.48 |
| [TDo1](02_labs/TDo1_forecasting_release/core.ipynb) | frozen, receipt pending | 80%/95% coverage 36/42 and 42/42; 28-day forecast staged |
| [TDo2](02_labs/TDo2_rl_safety_release/core.ipynb) | frozen, receipt pending | public safety cost 38.22 vs 39.03; gate decision pending |
| Capstone | drafted | 5 claims, quick replay passes; decision **HOLD** until receipts |

Frozen artifacts: `artifacts/final_forecast.csv` (`d7211b64…bd523529`) and `artifacts/q_table.npy` (`61cce191…7f19738e`). Do not overwrite them. The TD4 and TDo1 notebooks check reproduction and refuse to rewrite them.

## Pair release metadata

- **Team and rotating roles:** Omar Bari, Yassine Smach; experiment lead and evidence steward alternate per session (see `CONTRIBUTIONS.csv`)
- **Tested OS / Python / dependency lock:** Linux x86_64 / Python 3.12.3 / course `uv.lock` (reference run 2026-11-27)
- **Reference CPU / RAM:** 2-core Intel Xeon 2.1 GHz / 7 GiB
- **Expected two-strand replay time:** under 1 minute (measured ≈ 1 s)
- **Replay outputs:** `evidence/replay/forecasting/result.json` and `evidence/replay/reinforcement_learning/result.json`
- **Known failure or deviation:** none in replay; both instructor receipts pending
- **Immutable release tag and commit:** `REPLACE_ME`

## Run locally

Clone the repository and extract the course ZIP alongside it. From the repository root:

```sh
python scripts/prepare_course.py "../path-to-extracted-course"
uv sync --frozen --python 3.12
uv run python scripts/check_setup.py
```

The restore command checks the SHA-256 of all 14 runtime and data files and preserves local edits. Open a notebook with the repository's `.venv` kernel and run it top to bottom from a fresh kernel. To run everything headless:

```sh
for nb in 02_labs/*/core.ipynb; do uv run jupyter nbconvert --to notebook --execute --inplace "$nb"; done
```

## Handoffs and receipts

```sh
uv run python scripts/stage_release.py forecast   # copies the TDo1 file to artifacts/ (already done)
uv run python scripts/stage_release.py policy     # copies the TD4 table to artifacts/ (already done)
```

The instructor runs `scripts/controlled_rl_evaluator.py --seeds-file <private> --output <private>`; it writes per-policy aggregates only. When the receipts come back, put them in `evidence/controlled/` and run:

```sh
uv run python scripts/record_receipts.py --write   # verifies hashes and records the receipt IDs
```

Then re-run the TDo2 notebook (it applies the release gate to the returned aggregate), update the claim status/estimates in `claims_evidence.csv` and `report/release_brief.md`, and re-run the replay.

## Before tagging

```sh
uv run python scripts/quick_replay.py --config configs/replay.yaml
uv run python scripts/check_submission.py
```

`check_submission.py` lists anything still open: student IDs, team ID, tag/commit, hours, receipts and the final declarations. Record each partner's work in `CONTRIBUTIONS.csv`, tag the verified revision, and submit its URL and the archive on Moodle.
