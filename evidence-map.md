# Evidence map

Report update: 2026-12-08 (experiment 2 test). Accepted application source:
`4b8600c762bc4aea5abc9c8a28ad5043f048b730` (live main, PR #44; no open PRs). Previous documented source:
`eaa4cd867e12ec9fb662b637cbbbd415fb240a13` (S1–S3). Study checkpoint for
S1–S3: `ba12e3224b6594db70d1f78af4bd88f9f5c3cbb0`. Files were read
read-only (`git show`) at the source SHA. Evidence was read, not rerun. No
study, training or evaluation was run. The PDF was built and inspected locally.

`evidence/provenance.json` holds sizes and SHA-256 of the consulted source files
at the SHA above, plus the retained hashes of the earlier private T0/T2 evidence.
`evidence/summary.json` holds selected aggregates only. Evidence paths starting
`reports/T0-`, `reports/T2-` refer to the private evidence archive of the first
report. Paths `reports/validation-v1.*`, `reports/test-v1*` and `demo/` are in
the application repository at the source SHA. The PDF bibliography cites project
links (repository, findings, data-v1 release, validation and test reports).

## Revisions

| Role | Full SHA | Interpretation |
| --- | --- | --- |
| Accepted source main | `4b8600c762bc4aea5abc9c8a28ad5043f048b730` | Scope of this report (PR #44). CI run 48147741644: 406 passed. |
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
| Abstract, 1.1 | Both experiments, numbers from the rows below | Two populations kept separate. |
| 2.1, special-rule flag | `S1.md` correctness audit; `S2.md` design | v1 flagged `2023_18_R` (US) instead of `2023_17_R` (Qatar). Both in train. v1 val/test special groups are one 2025 race each (`validation-v1.md`, `test-v1.md`), Monaco and Qatar 2025. Flag is not a feature. |
| 2.4, F1DB roster, 1826 keys | `cohort-audit.md` Inputs | F1DB v2025.24.0, CC BY 4.0. |
| 2.4, Pérez 52/91, Verstappen 52/88/2919, 24 entries 2025 | `cohort-audit.md`, `docs/single-driver-v2.md` | Selection by human decision (2026-12-01). |
| 2.4, Table 2.2 blocks | `S2.md` design, `S2-inputs.json` race_blocks, `S3.md` coverage | Fit 33 of 44 races. Excluded 2025 races per `S2.md` race table. |
| 3.2, `stops_done` meaning | `S1.md` stint observations; `S3.md` | Counts FastF1 Stint transitions. v1 results unchanged. |
| 3.4, S2/S3 models and inputs | `docs/single-driver-v2.md`, `S2-protocol.md`, `S3-protocol.md`, `configs/v2/` | All-driver reference 35150 rows. MLP [32,16], dropout 0.2, seed 42, patience 8. |
| 3.5, episode metric | `docs/single-driver-v2.md` Alert and timing measures | Timely = offset −1 or 0. |
| 3.6, three dashboard views | `app/streamlit_app.py`, runbook T13a | Deployment unverified (HANDOFF, PROJECT_STATE). |
| 4.1, cutoff checks, hash guard | `S1.md`, `S2.md`, `S3.md` checks | v1 predict guard gap: no mismatch in frozen v1 runs. |
| 4.4, Table 4.3, S2 | `S2.md` threshold table and one-to-one timing table; `S2-historical.json` | 2025 r1–12 = v1 validation races. False alarms = unmatched episodes in 8 races. |
| 4.4, Table 4.4, paired | `S2.md` and `S3.md` paired bootstrap tables | 1000 paired race draws, seed 42. Lap precision +0.077 and +0.375 k=1 false lap alarms from `S2.md`. |
| 4.5, Table 4.5, S3 | `S3.md` development comparison and timing tables; `S3-selection.json` | 2024 chose thresholds and epochs: development evidence. Mean absolute error from the timing table. |
| 4.5, 82/20 laps, 1.5%/1.3%, Zhou example | `S3.md` visit audit and coverage tables | |
| 4.5, D8 | `S2.md`, `S3.md` checks | Highest S3 value 0.500 AP on one SC/VSC change. |
| 3.6, final evaluation plan | `U1-protocol.md` (AGREED) sections 1–4 and gates; `U2-freeze.json` | Candidate traffic logistic; comparators focal and all-driver logistic; timely rate, 0.5 false alarms per race, 97.5% Bonferroni, 1000 draws seed 42. |
| 3.6, reproduction before freeze | `U2-reproduction.json` checks | Inputs byte-identical, counts and keys identical, thresholds/AP/F1 equal at three decimals. |
| 3.6, runner equivalence | `U3.md`, `U3-selection.json`, `U3-historical.json` `equivalence.all_equal` | Exact on 2024 and 2025 r1–12. The U3 2024 rule check is not reported as evidence. |
| 4.1, 406 tests | CI run 48147741644 on the source SHA | |
| 2.4, Table 2.2 last row | `U4-test.json` eligibility | 11 of 12, 660 laps, 16 changes; Belgium 2025 (`2025_13_R`) wet. |
| 4.6, Table 4.6 and text | `U4.md`; `U4-test.json` `primary`, `comparisons`, `secondary.models.*.groups`, `alert_timing` | Both comparisons tie. Late = offset +1. AP CI 95%. Qatar 2025 from the special_tyre_rule group. |
| 5, conclusions, residual risk, single approver, completion table | `U4.md` residual risk and deviations; `U4-approval.json` `approved_by` | Remaining: deployment verification, v2 dashboard view, T14. |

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
| Implementation / realization | Ch. 2-3, Figure 3.1 | Dashboard shows experiment 1 only. |
| Technologies and their roles | 3.7, Table 3.1 | |
| Tests and conclusions | Ch. 4, 5.1 | Both tests have 11 races; experiment 2 test has 16 changes. |
| Possible applications | 5.3 | Historical analysis only. |
| Degree of goal completion | Table 5.1 and text | Main goal and experiment 2 achieved; presentation partial. |

The PDF was built locally (18 pages) and every page was inspected; see
`report-state.json` for the toolchain and result.
