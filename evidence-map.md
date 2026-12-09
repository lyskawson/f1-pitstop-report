# Evidence map

Report update: 2026-12-09 (experiment 2 networks and paper comparison). Accepted
application source: `f75499581a5d4e14bc1a0cec30bf07ba7e4a4111` (live main, PR #62; no
open PRs). Previous documented source: `4b8600c762bc4aea5abc9c8a28ad5043f048b730`
(U4). Files were read read-only at the source SHA. Evidence was read, not rerun.
No study, training or evaluation was run. The PDF was built and inspected locally.

`evidence/provenance.json` holds sizes and SHA-256 of the consulted source files
at the SHA above, plus the retained hashes of the earlier private T0/T2 evidence.
`evidence/summary.json` holds selected aggregates only. Evidence paths starting
`reports/T0-`, `reports/T2-` refer to the private evidence archive of the first
report. Paths `reports/validation-v1.*`, `reports/test-v1*` and `demo/` are in
the application repository at the source SHA. The PDF bibliography cites only
external works (Sasikumar et al. 2025, FastF1, F1DB); the repository URL is on
the title page, and project files are traced here instead.

## Revisions

| Role | Full SHA | Interpretation |
| --- | --- | --- |
| Accepted source main | `f75499581a5d4e14bc1a0cec30bf07ba7e4a4111` | Scope of this report (PR #62). CI run 48377649312: 476 passed. |
| R1 merge | `f0958b6` | PR #61. Paper protocol, single test; freeze SHA-256 `90d2cdac...`; release runs-r1. |
| D1 merge | `e2fe299` | PR #60. Dashboard rebuilt around the two experiments; packs demo/exp1, demo/exp2. |
| Previous report scope | `4b8600c762bc4aea5abc9c8a28ad5043f048b730` | U4 (PR #44). CI run 48147741644: 406 passed. |
| U4 test merge | `118441d` | PR #43. Single scoring at `9f1726a` (approval PR #42). |
| U3 runner merge | `20fae91` | PR #41. Runner code `1ba393b`. |
| U2 freeze merge | `b0d88b4b` | PR #39. Reproduction code `1054acb`. Archive `runs-v2-s2s3.tar.gz` SHA-256 `748321fb...2f79`, published in release [runs-v2-s2s3](https://github.com/lyskawson/f1-pitstop/releases/tag/runs-v2-s2s3) with `runs-v2-u3.tar.gz`. |
| Previous report scope | `eaa4cd867e12ec9fb662b637cbbbd415fb240a13` | S1–S3 (PR #31). CI run 46900292378: 386 passed. |
| Study checkpoint | `ba12e3224b6594db70d1f78af4bd88f9f5c3cbb0` | S3 merge, PR #29. CI run 46867836272. |
| S2 merge | `c3d3f9478b709ec19d98d92caa0ad255bdf2f21a` | PR #28. Producer code `0059939`, inputs frozen `4248c09`, models frozen `1aeb39b`. |
| S1 merge | `df49a9e7d4e2833b51231745068d15a1d6c9962d` | PR #27. Cohort audit and roster. |
| S3 producer | `ed237f1d` / `e837e2eb` / `82ca09e0` | Local pre-rebase SHAs: code, frozen inputs, frozen fits (S3 report). |
| T13a merge | `f82a10e9eaf9cf7e1b5bf3d215d863b65d862f76` | PR #25. Field heatmap and model comparison views. |
| Previous source main | `1c76890244470588e5778fe38ad63579aca4f9d4` | T12b, scope of the previous report. |
| First source main | `5ba376f904b58caf2072ce807cc822db7a90ccc6` | T2, scope of the first report. |
| T11 runs produced at | `f91914766761844937bd1e83e77740daa5af8a17` | Code revision of all 36 runs; validation study. |
| T12 test evaluation at | `75b39bc7d1c3ceaf01cd53ae904dabbaf81041f9` | Single locked test evaluation. |
| T12 merge | `19cfcb01341da7d938cab5484e28415694778f39` | PR #21, 359 tests in CI per handoff; T12b merge 1c76890: 363 tests, CI run 45828093141. |
| Demo export commit | `0b0b55e5fa32b604fc8548dd127337e89e85b8e6` | `demo/metadata.json`: `export_git_commit`. |
| T0 corrected audit | `49a38c9089cfa992287f832ef48b57f6089f72ef` | Corrected `summary-after.json`. |
| Snapshot producer | `e96ae051380b927f20017dfb98f411f0a3ffe38e` | Produced data-v1 candidate. |
| T2 corrected verifier | `e4d484d62e52b85bb1642b2ed78d4b7af3c01290` | Verifier before merge 5ba376f. |

Stage merge commits (HANDOFF.md): T4c b2f2db0, T4d f1b3676, T4 c4bde16, T6 9859030,
T8 2f97102, T5b ac26cf4, T9 ad4ce2a, T10 67460cd, T11 228f320, T7 38a17d3,
T12 19cfcb0 (full SHAs and PR/CI links in `docs/handoff/HANDOFF.md` at the source SHA).
Earlier: T2c PR #4 (`3de4c38`), T3 `515e72e`, T5 `4927786`.

## Claims in the PDF

Chapter and section numbers refer to the five-chapter report. Experiment 1
claims (all drivers, v1) are unchanged. Experiment 2 rows follow the v1 rows.

| PDF location / claim | Source artifact and selector | Qualification |
| --- | --- | --- |
| 1, goal, sample key, time cutoff | `docs/decisions.md` Context, D2, D5 | Next-lap tyre change; no optimal-strategy claim. |
| 2.1, 92 races, 101290 raw rows, shared archive | `HANDOFF.md` "Shared data"; T2 `coverage-summary.json`; data-v1 release | Archive SHA-256 `f30bff5f...c09`. Raw coverage, not dataset size. |
| 2.1, 780 Compound nulls, 18 whole-race exclusions, cleaning thresholds | T0 `summary-after.json`; D3 | Unchanged from the first report. |
| 2.1, legacy acquisition times unknown | `docs/contracts.md` raw snapshot section and contract change log 2026-11-08 (T2c) | Scoped allowance for legacy cache sources only. Formal human acceptance of data not recorded in sources read. |
| 2.2, label rule | `docs/decisions.md` D2 (revised 2026-11-24); `labels.py`; `accepted-work.md` T3 | Unresolved visits omitted by design; all v1 confirmation mappings are empty. |
| 2.2, 1706 positives, 1167 omitted | `accepted-work.md` T3 (`training-label-summary.json` of the author) | Training split only, transcribed author aggregates. |
| 2.2, 3339 / 3363 Jolpica matches | T0 `summary-after.json` sums of `e_pit_matches` | Audit proxy for the old indicator, includes penalties. |
| 2.3, Table 2.1 splits and sample counts | `HANDOFF.md` "Shared data"; `reports/validation-v1.md`, `reports/test-v1.md` (val and test lap and positive counts); D4; `manifests/splits.json` | Train counts only from HANDOFF/accepted-work. Race counts 53/10/11 of 68/12/12. |
| 2.5, causality rules | `docs/decisions.md` leakage rules, D5; `docs/contracts.md` feature rules 1-11, lap-count section | `lap_time_rel` 0 until first accurate lap (approved 2026-11-25). |
| 2.5, lap-count announcement examples | T0 summary races `2023_14_R`, `2025_11_R` | Final announcements precede all recorded lap ends; no leak shown. |
| 3.1, pipeline, manifest, verifier | `ingest.py`, `cli.py`, `docs/runbook.md` T2, T4, T12b | Content checks beyond hashes. |
| 3.2, 15 features, window 15, 16 channels | `contracts.py`, `docs/contracts.md`, D5 | Standardized: nine features, per contract rule 7. |
| 3.3, model descriptions | `src/pitstop/models/*.py`, `configs/final/*.yaml`, D6, D7, runbook T8-T10 | MLP 64-32, GRU 2 layers, TCN receptive field 29; patience 8. |
| 3.3, tuning grid, seeds, per-run times | `validation-v1.md` Tuning; HANDOFF environment notes | Grid lr x hidden at seed 42; times at 12 threads. |
| 3.5, metric and threshold procedure | D8; `metrics.py`, `evaluate.py`; runbook T5 | Synthetic verification only for perfect scores. Leak alarm at 0.6. |
| 3.6, dashboard and demo pack | `app/streamlit_app.py`, runbook T7/T12b, `demo/metadata.json` | Pack: 3 races, seed-42 runs, event names, SHA-256 of payloads. Heatmap and comparison views added in T13a; deployment unverified. |
| 4.1, review finding | T4 review | Rival PitInTime leak fixed in T4. Earlier CI: run 45828093141 for 1c76890 (363 passed). |
| 4.2, validation results | `reports/validation-v1.md` Tuning, Models, Green vs SC/VSC, paired bootstrap | Means over seeds 42-44; val bias caveat quoted from the report. |
| 4.3, Table 4.2 test results | `reports/test-v1.md` Models val vs test, test groups, paired bootstrap | Single evaluation; no ranking claimed; 11 races. |
| 4.3, val to test comparison | Both reports | Interpretation: selection bias plus different races. Not tested separately. |
| Abstract, 1, paper values | Sasikumar et al. 2025 PDF: Table 2 (Bi-LSTM F1 0.81), Figure 9 legend (AUC-PR 0.879), Section 3 (2020-2024, final eight 2024 races as test) | Quoted, not reproduced. |
| 2.1, special-rule flag | `S1.md` correctness audit | Unchanged. |
| 2.4, F1DB roster, 1826 keys | `cohort-audit.md` Inputs | F1DB v2025.24.0, CC BY 4.0. |
| 2.4, Pérez 52/91, Verstappen 52/88/2919, 24 entries 2025 | `cohort-audit.md` | Selection by human decision (2026-12-01). |
| 2.4, Table 2.2 folds and test block | `N2b.md` fold table; `N2.md` / `N2-test.json` (11 races, 660 laps, 16 changes) | Miami and Austria 2025 exclusions from `S2.md`; Belgium 2025 wet. |
| 3.4, earlier attempts | `S2.md`, `S3.md` (7 vs 3 of 28), `U4.md` (3 of 16 each, tie), `N1.md` / `N1-v1-comparison.md` (8 ties, 1 failure; fit 33 races, 60 changes) | Short history only; result tables removed. |
| 3.4, Stage A, Stage B, CV reasons and limits | `docs/decisions.md` D13; `N2a.md`; `N2b.md` design, fold scaling, selection | k rule fixed before fits. LR/10, E 0-30. |
| 3.5, D8 note | `R1.md` | Values above 0.6 in R1 are the measured protocol effect. |
| 3.6, final evaluation plan | `N2-test-protocol.md`; `U1-protocol.md`; `N2-approval.json`; `N2-test-started.json` | 27 comparisons; contamination (v1, U4, N1 seen) stated. |
| 3.7, dashboard, Figure 3.2 | `app/streamlit_app.py`, `demo/exp1|exp2/metadata.json`; `app/screenshots/experiment2.png` | Crop box and hashes in `evidence/provenance.json` `figures`. Deployment unverified. |
| 4.1, 476 tests, N2 checks | CI run 48377649312; `N2a.md` (200 truncation rows); `N2b.md` Checks | |
| 4.4, Stage A validation | `N2a.md` variant table, per-run table, seed means, paired tables | 0.1456 vs 0.1442; per-run AP 0.137-0.156. |
| 4.5, Table 4.3 | `N2b.md` selection table (per seed), seed means computed from it | Timely = timely / (3 x 103). |
| 4.6, Table 4.4 and text | `N2.md` U1 table, per-seed and seed-mean tables, all-driver AP table; `N2-test.json` | All 27 failures; v1 false alarms 0.82-1.55. |
| 4.7, Tables 4.5-4.6, input signal | `R1.md` test table and steps; `R1-test.json`; `R1-input-signal.json` | R4 has other rows and row bootstrap. Input check on validation only, R1 without lap time. |
| 5, conclusions, limitations, future work, completion table | `N2.md`, `R1.md`, `PROJECT_STATE.md` | Future work stated without numbers. Remaining: deployment verification, T13c replay, T14 README/Colab. |

## Technical details retained outside the PDF

`runbook.md` retains environment pins, commands, file formats and operational
controls. Numeric detail removed from the PDF stays in `evidence/summary.json`.
Additional items from the first report:

| Evidence detail | Original selector / interpretation |
| --- | --- |
| Seasons 22/22/24/24 races | T2 coverage summary `requested_by_season`. |
| Miami driver 4: 24 missing Compound / 57 rows | T0 summary, race `2025_06_R`, driver `4`. |
| Penalty example Baku 2022, driver 6, laps 3-4 | T0 summary race `2022_08_R`, `b_penalties`; Stint 1 to 2, TyreLife 3 to 4, MEDIUM. Table removed from the PDF. |
| 24 unmatched Jolpica visits | Sum of `e_pit_matches.unmatched_jolpica`. |
| Lap-count examples | `2023_14_R`: 53, 52, 51; `2025_11_R`: 71, 70. |
| Japan 2022: 53 planned / 29 raw max / 28 non-generated max | T0 race `2022_18_R`. |
| 97 in-lap offsets beyond recorded lap end | Sum of `a_pit_boundaries.PitInTime.outside_lap`. |
| Exact SC 2806 / 0 accurate; any SC 5260 / 1017 | T0 `g_accuracy`. |
| T3 omission reasons 1025 / 61 / 78 / 2 / 1; evidence 1337 + 369 | `accepted-work.md` T3. |
| Tuning grid per model | `validation-v1.md` Tuning table. |
| Group metrics (green / SC-VSC / special tyre rule) | Both reports; `evidence/summary.json`. |

## Data and template identity

Archive `data/raw/v1.tar.gz`: 1438537 bytes, SHA-256
`f30bff5fdaa6c280203483e878ca1e4c9189761e7471b6e8a83d74d93e09c410`
(data-v1 release). Manifest SHA-256 (processed-data hash used by all runs):
`36ee960d81516ad4c3a4b514686d13da667f393868d567b39c99557ea376f0f5`.
runs-v1 release archive SHA-256:
`122b60c80561a9f32d361b2431c44b854ba16691b44d41e2acbb954bc94986f6`.
Template identity and title-page metadata are unchanged (`evidence/provenance.json`).
The retained data archive and runs are not part of this repository.

## Course requirement checklist

| Supplied requirement | Current primary section | Limitation |
| --- | --- | --- |
| Description of the project | Abstract, Ch. 1, 3.1 | Two experiments. |
| Implementation / realization | Ch. 2-3, Figures 3.1-3.2 | Deployment unverified. |
| Technologies and their roles | 3.8, Table 3.1 | |
| Tests and conclusions | Ch. 4, 5.1 | Both tests have 11 races; experiment 2 test has 16 changes. |
| Possible applications | 5.3 | Historical analysis only. |
| Degree of goal completion | Table 5.1 and text | Main goal, both experiments and the paper comparison done; presentation partial. |

The PDF was built locally (20 pages) and every page was inspected; see
`report-state.json` for the toolchain and result.
