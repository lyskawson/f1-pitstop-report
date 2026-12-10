# F1 pit stop prediction: academic report

Polish living report for the Neural Networks course, based on accepted
application source `f75499581a5d4e14bc1a0cec30bf07ba7e4a4111` (2026-12-09;
the previous version covered `4b8600c`, U4).
The report presents two experiments and a comparison with the paper of
Sasikumar et al. (2025). Experiment 1 is the all-driver v1 study.
Experiment 2 finds the best networks for Max Verstappen: Stage A (v1
networks on all drivers with two race-situation inputs) and Stage B
(fine-tuning on Verstappen with leave-one-season-out CV), tested once on
2025 rounds 13–24. The paper comparison (R1) adds the paper's protocol step
by step. Open work: deployment verification, race replay (T13c) and the
final README (the Colab notebook was dropped on 2026-12-10: the supervisor asked for the GitHub repository).
The PDF was built locally (20 pages) and every page was inspected.

## Update summary (2026-12-10, race replay tab)

- Section 3.7 and the completion table describe the fifth dashboard tab,
  the race replay (application T13c, PR #68, main `447e296`). Non-breaking
  spaces tie single-letter words to the next word. No result changed.

## Update summary (2026-12-10, accepted; dashboard tab and bibliography)

- The team accepted the 2026-12-09 report (arkregiel, 2026-12-10). Small
  edit: the dashboard section (3.7) and completion table describe the fourth
  tab, the paper comparison (application D2, PR #65, main `e44f23c`); the
  paper's authors are joined with Polish "i" in the bibliography. No result
  changed.

## Update summary (2026-12-09, experiment 2 networks and paper comparison)

- Introduction starts from the paper. Experiment 2 methods now describe
  N2 Stage A/B, why CV is used only there and its limits, with S2/S3/U4/N1
  as a short history. New results: Stage A validation (4.4), Stage B folds
  (4.5, Table 4.3), N2 test (4.6, Table 4.4) and the paper comparison (4.7,
  Tables 4.5–4.6, input signal). The S2/S3/U4 result sections and tables were
  removed. New dashboard description with Figure 3.2. Abstract, conclusions,
  limitations, future work and completion table rewritten. Bibliography: the
  paper, FastF1 and F1DB only. CI test count 476. Experiment 1 text and
  numbers are unchanged.
- Sources: [N2a](https://github.com/lyskawson/f1-pitstop/blob/f75499581a5d4e14bc1a0cec30bf07ba7e4a4111/reports/experiment2-n2/N2a.md),
  [N2b](https://github.com/lyskawson/f1-pitstop/blob/f75499581a5d4e14bc1a0cec30bf07ba7e4a4111/reports/experiment2-n2/N2b.md),
  [N2 test](https://github.com/lyskawson/f1-pitstop/blob/f75499581a5d4e14bc1a0cec30bf07ba7e4a4111/reports/experiment2-n2/N2.md),
  [R1](https://github.com/lyskawson/f1-pitstop/blob/f75499581a5d4e14bc1a0cec30bf07ba7e4a4111/reports/paper-replication/R1.md).

## Previous update summary (2026-12-08, experiment 2 test)

- Added the frozen evaluation plan and reproduction (3.6), the experiment 2
  test result on 2025 rounds 13–24 (4.6, Table 4.6) and its block row in
  Table 2.2. Updated the abstract, introduction, conclusions, completion
  table and limitations. Removed the five open decisions, now resolved by
  the U1 protocol. Experiment 1 text and numbers are unchanged; the CI test
  count is 406 on the source main.
- Sources: [U1 protocol](https://github.com/lyskawson/f1-pitstop/blob/4b8600c762bc4aea5abc9c8a28ad5043f048b730/reports/single-driver-v2/U1-protocol.md),
  [U2 freeze](https://github.com/lyskawson/f1-pitstop/blob/4b8600c762bc4aea5abc9c8a28ad5043f048b730/reports/single-driver-v2/U2-freeze.json),
  [U3 runner](https://github.com/lyskawson/f1-pitstop/blob/4b8600c762bc4aea5abc9c8a28ad5043f048b730/reports/single-driver-v2/U3.md),
  [U4 result](https://github.com/lyskawson/f1-pitstop/blob/4b8600c762bc4aea5abc9c8a28ad5043f048b730/reports/single-driver-v2/U4.md).

## Previous update summary (2026-12-08, S1–S3)

- Added an unnumbered abstract and experiment 2 throughout the five chapters:
  F1DB race roster and race blocks (2.4), specialist models and new inputs
  (3.4), alert-episode metric (3.5), S2 and S3 results (4.4, 4.5), conclusions
  and open decisions (5).
- Kept experiment 1 methods, results and limitations. Corrected factual text:
  the v1 special-rule flag (US 2023 instead of Qatar 2023, no effect on v1
  results), the meaning of `stops_done`, the three dashboard views (T13a),
  386 CI tests on the source main.
- Sources: [S2 report](https://github.com/lyskawson/f1-pitstop/blob/eaa4cd867e12ec9fb662b637cbbbd415fb240a13/reports/single-driver-v2/S2.md),
  [S3 report](https://github.com/lyskawson/f1-pitstop/blob/eaa4cd867e12ec9fb662b637cbbbd415fb240a13/reports/single-driver-v2/S3.md),
  [S1 audit](https://github.com/lyskawson/f1-pitstop/blob/eaa4cd867e12ec9fb662b637cbbbd415fb240a13/reports/single-driver-v2/S1.md),
  [application state](https://github.com/lyskawson/f1-pitstop/blob/eaa4cd867e12ec9fb662b637cbbbd415fb240a13/PROJECT_STATE.md).

This is an independent source repository. The application is
[lyskawson/f1-pitstop](https://github.com/lyskawson/f1-pitstop).
The report repository is
[lyskawson/f1-pitstop-report](https://github.com/lyskawson/f1-pitstop-report).
The PDF and ZIP are generated deliverables, excluded from source control.

## Build

Use a standard TeX Live installation with **pdfLaTeX and BibTeX**. The
needed packages include `xurl` and the `abbrvurl` style from `urlbst`; a TeX Live
*basic* scheme lacks both (install `xurl` with `tlmgr --usermode` and copy
`abbrvurl.bst` from CTAN into `TEXMFHOME`). From this directory:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build main.tex
```

Output: `build/main.pdf`. No shell escape, downloaded assets, external fonts,
application checkout, cache or datasets are needed. Without latexmk, run
`pdflatex -output-directory=build main.tex`, then
`bibtex build/main`, then pdfLaTeX twice more. Create `build/` first.
For a source archive after committing:

```sh
git archive --format=zip --output=build/f1-pitstop-report-source.zip HEAD
```

`main.tex` preserves the supplied report class and title page (authors, student
numbers, supervisor, course, PWr logo and application URL). `chapters/` contains
the narrative; `bibliography.bib` is the sole bibliography. New standalone
figures belong in `figures/`. The data-flow figure is native LaTeX; `figures/dashboard-exp2.png` is a crop of the application screenshot (provenance in `evidence/provenance.json`).
The preamble retains Polish support, serif typography, chapter numbering,
A4/25 mm margins and restrained headers. Unused minted/svg, duplicate packages
and decorative listing/table styles were removed. No license is asserted for
the supplied template or university logo.

## Overleaf: source import

Upload `build/f1-pitstop-report-source.zip` as a new project, or upload its source
files. Select **main.tex** as Main document and **pdfLaTeX** as Compiler.
Compile with the normal Overleaf build. The source project is self-contained;
the ZIP must not include `.git/`, build output, private notes or application data.
The ZIP was rebuilt locally from a clean extraction. Actual compilation in
the Overleaf service has not been tested.

## Overleaf: optional synchronization

Both direct Git and GitHub synchronization require premium access; institutional
access may qualify. No Overleaf account or Git endpoint has been connected.
Use one synchronization route and coordinate edits before transferring changes.

**GitHub route:** the project owner links the appropriate GitHub account in
Overleaf, then chooses New project → GitHub repo and imports this report
repository. Overleaf cannot connect an existing Overleaf project to an existing
GitHub repository. Transfers are manually triggered under Integrations → GitHub:
pull GitHub changes before editing and push Overleaf edits when ready. See the
[official GitHub synchronization guide](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/github-synchronization).

**Direct Git route:** obtain the actual project's Git URL from Integrations → Git.
Authenticate using Overleaf's supported credential flow; never put a token in
the remote URL, README, logs or repository. For the initial connection, clone
that endpoint separately, inspect its default branch with
`git ls-remote --symref <PROJECT_GIT_URL> HEAD`, and compare its files with this
report. Integrate both histories/content before pushing: the existing template
may have independent history and human edits. Do not blindly overwrite it or
force-push. Only after that reconciliation, the report repository may use an
`overleaf` remote and push to the **observed** remote branch. New projects use
`main`; older ones may use `master`. See the
[official Git integration guide](https://docs.overleaf.com/integrations-and-add-ons/git-integration-and-github-synchronization/git-integration).

Keep the public report repository as the GitHub side, never the application
repository. Before later publication fetch report-remote changes, merge
colleagues' edits, resolve conflicts, build and inspect the PDF, then push
normally. Neither integration is an automatic background updater of this report.

## Evidence and maintenance

- `runbook.md`: technical details, exact versions, CLI behavior and operational
  controls kept outside the academic narrative.
- `evidence-map.md`: claims, selectors, revisions, limitations and course checklist.
- `evidence/provenance.json`: SHA-256 identities of consulted source/evidence
  artifacts and the template, with no private machine paths.
- `evidence/summary.json`: selected existing aggregate findings, no raw data/logs.
- `report-state.json`: documented application revision, covered stages, unresolved
  questions and exact build/visual-check status.

The current PDF has an unnumbered abstract and five chapters: goal/scope,
data/preparation, methods/implementation, experiments/results, and
discussion/conclusions. Label uncertainty and causal availability have one
main home in chapter 2; the compact completion summary is in Table 5.1. Software checks and
the results of both experiments are in chapter 4, each section and table
naming its experiment, evaluation block and population. Replace plans
with realized methods/results as work lands rather than keeping both accounts.

Write the PDF as a continuous account of the project that grows with completed
work. Do not introduce it with a code SHA, update date or snapshot description,
and do not frame status captions around a source revision. Keep exact code
revisions, update records and editorial notes in this README, the evidence map
and report-state.json. Preserve scientific limitations and identify experimental
inputs where needed for interpretation.

Use neutral academic descriptions such as “data were collected in a local
cache”. Avoid naming an operator or describing personal accounts and
authentication in the PDF unless essential to the scientific explanation.
Prefer short, complete sentences separated by periods to semicolons.

The first 15-page version is retained in Git history at `66efab4`, with a local
PDF/source backup in ignored `build/archive/pre-edit1/`. The current editorial
target was 9–11 pages without changing fonts or margins (the update through
T12b built to 13 pages; with experiment 2 the report has 18 pages).
For the final report, 18–22 pages is only a planning envelope: reserve roughly half the body for
models, experimental method, results and interpretation, and adjust when actual
content warrants it. All course requirements take precedence over page counts.

On a later request to update the report, resolve accepted local application
`main` once and read files at that exact SHA (read-only `git show` or an archive).
Compare against `report-state.json`, inspect changed implementation/tests and
existing evidence, then rewrite the affected narrative and conclusions. Preserve
human edits and integrate report-remote changes. Never train or evaluate the
locked test split merely to fill the report. Update provenance/state, rebuild,
inspect **every page**, commit and push only this repository. A new source ZIP
is template input: compare it and preserve existing narrative/human edits.

No automatic monitoring or active Overleaf sync is claimed. No raw race data,
private evidence logs, cache, tokens, models or additional personal metadata
belong here. Title-page metadata is the explicitly supplied exception.

## Template provenance and validation

Base: the five-file Overleaf project supplied by Alek, extracted as
`Sieci_neuronowe_projekt`, inspected on 2026-11-09. No newer ZIP was supplied
during this update. Original input hashes are in `evidence/provenance.json`;
the original copy was left unchanged. Only the necessary logo was copied as a
binary asset, without foreign Git metadata.

Local compilation, portability and page inspection are recorded in
`report-state.json`. The source PDF is intentionally a report on work in
progress: deployment verification, a v2 dashboard view and final
documentation remain open.
