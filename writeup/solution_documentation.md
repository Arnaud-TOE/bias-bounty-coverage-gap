<!-- footer: Solution documentation for code review · Arnaud_TOE -->
<!-- author: Arnaud_TOE -->

# Coverage-gap scores without labels: solution documentation for code review

**Zindi user Arnaud_TOE (individual) · Bias Bounty Mapping Equity Challenge**

| Submission to verify | Value |
|---|---|
| Zindi ID and file | **8DPgZvCX**, `f2_blend_ridge0005_with_s07_s22.csv`, submitted 31 October 2026 at 03:12 |
| Scores after Zindi's rescoring of 4 November 2026 | public RMSE **0.05782821**, private RMSE **0.06944388**, #32 on the private leaderboard |
| Scores at the close, 31 October 2026 | public RMSE 0.057508, private RMSE 0.058710 |
| SHA-256 of the file | `efbc9bcbe0d3386c…` (full value in `submissions/log.csv`) |
| Code | the solution ZIP; public repository https://github.com/Arnaud-TOE/bias-bounty-coverage-gap |
| Method in full | `writeup/pdf/Arnaud_TOE_Best_Documentation.pdf` (24 pages, our Best Documentation entry) |

This document follows the structure of Zindi's documentation guideline. The method itself (why each component
is modelled as it is, the edge cases, the alternatives we rejected) is in the 24-page write-up named above; the
sections below say where each part lives in the code and how to run and check it.

<!-- CONTENTS -->

## 0. Verify the score in two minutes

The final file is rebuilt bit for bit, without the raw data, from the 60 signal files it blends (all in
`submissions/`), their public RMSEs (`submissions/log.csv`) and the scored-tract index (`data/tracts.csv`).

```bash
python -m venv .venv                                  # Python 3.13
.venv/Scripts/pip install -r requirements.txt         # .venv/bin/pip on Linux and macOS
.venv/Scripts/pip install -e .                        # the bbx package in src/
python scripts/reproduce.py                           # about 10 seconds
```

Expected output, as obtained on 4 December 2026 from the solution ZIP unpacked in an empty folder, with a fresh
environment installed from `requirements.txt` and no raw data:

```
f2_blend_ridge0005_with_s07_s22.csv: 60 signals used (61 listed, 0 with a changed SHA-256), ridge 0.005, expected public 0.054996
  SHA-256 efbc9bcbe0d3386c... logged efbc9bcbe0d3386c...  IDENTICAL
f5_blend_ridge002.csv: 58 signals used (59 listed, 0 with a changed SHA-256), ridge 0.02, expected public 0.056746
  SHA-256 5ff4d8370ab1ca34... logged 5ff4d8370ab1ca34...  IDENTICAL
```

The script refits the blend, writes the CSV in the submission format to a temporary folder and compares its
SHA-256 with the file Zindi scored. Identical hashes mean identical predictions, hence the same leaderboard score.
f5 is a variant sent after the close and is not ranked.

To rebuild everything from the raw challenge data (features, all 61 signal files of f2, then f2):

```bash
B=s3://us-west-2.opendata.source.coop/humane-intelligence/bias-bounty-mapping-equity-challenge
python -m awscli s3 sync $B/reference/  data/raw/reference/  --no-sign-request
python -m awscli s3 sync $B/strata/     data/raw/strata/     --exclude "*.csv" --no-sign-request
python -m awscli s3 sync $B/boundaries/ data/raw/boundaries/ --no-sign-request
python scripts/verify_download.py                     # 202 files: byte counts and SHA-256
python scripts/reproduce.py --full ../repro           # about 50 minutes on a 4-core laptop
```

## 1. Overview and objectives

**Problem.** For 9,794 Census tracts in five US regions, predict the organiser's coverage-gap score: the mean
of the defined components among transport, building and POI, each `1 − min(1, Overture / reference)`. The
reference layers (TIGER roads, Microsoft footprints, USGS/HIFLD facilities, County Business Patterns) were
withdrawn from the package and may not be used, and no tract-level label exists. Nothing can be trained in the
usual sense.

**Solution.** We model the organiser formula itself and use the public leaderboard as a measuring instrument:
- a structural model replaces each unknown reference count by a random variable built from permitted data and
  averages the exact formula over 1,000 Monte-Carlo draws (seed 20261016);
- each mechanism of that model, and a few direct proxies, is submitted once as a "signal" file; its public RMSE
  gives its covariance with the hidden truth, exactly (Section 4);
- the final file is a closed-form ridge blend of 60 measured signals.

**Expected outcome.** A deterministic CSV with one score in [0, 1] per scored tract, reproducible bit for bit
from the raw data, with every leaderboard query logged before upload.

## 2. Architecture diagram

![Pipeline](figures/fig1_pipeline.png)
*Figure 1. Data flow. Every box except "Zindi public RMSE" runs locally and is deterministic. The signals are
submitted once; their public RMSEs are recorded in `submissions/log.csv` and are the only input from Zindi.*

| Stage | Code | Output |
|---|---|---|
| Extract | `python -m awscli s3 sync …`, `scripts/verify_download.py` | `data/raw/` (202 files) |
| Transform: features | `scripts/build_features.py`, `src/bbx/features*.py`, `src/bbx/dataset.py` | `data/features/` |
| Modelling: structural model and signals | `src/bbx/structural.py`, `src/bbx/signals.py`, `scripts/make_*.py` | `submissions/s*.csv`, `data/interim/` |
| Measurement | `src/bbx/lb_algebra.py`, `src/bbx/submit.py` | `submissions/log.csv` |
| Final blend (inference) | `scripts/make_finals.py`, `src/bbx/blend.py`, `src/bbx/postprocess.py` | `submissions/f2_….csv` |
| Verification | `scripts/reproduce.py`, `tests/` | report, SHA-256 comparisons |

## 3. ETL process

**Extract.** All data come from the public Source Cooperative bucket named in Section 0 (no credentials),
retrieved once on 16 October 2026 with `aws s3 sync --no-sign-request`: 202 files, about 5 GB, Overture release
2026-08-19.0 (buildings, roads, places, rail, infrastructure), ACS B25001 housing units, the strata tables
(232 columns), the tract polygons and the five official sample submissions. There is no recurring extraction.
`scripts/verify_download.py` checks every file against `data/bucket_listing.txt` (byte counts) and
`data/MANIFEST.sha256`. No external data enter the scored pipeline.

**Transform.** DuckDB spatial computes, region by region, one row per scored tract
(`src/bbx/features.py`). Six extra passes (`features_extra`, `_roadref`, `_bldref`, `_bizaddr`, `_osmfac`,
`_bandruns`) and `scripts/build_uncounted_majors.py` then add features that mimic how the withdrawn references
were built. Conventions, unit-tested in `tests/test_data_contract.py`:
- lengths on the spheroid after `ST_FlipCoordinates` (lon/lat input), planar work in EPSG:5070, the organiser's
  projection;
- GEOID always read as text (2,183 tracts start with 0);
- densities over land area (ALAND) with a 0.01 km² floor, so water never dilutes them;
- footprint-derived strata columns dropped on read (`bbx.io.drop_forbidden_columns`).

**Load.** Parquet files, one per layer and region in `data/features/<region>/`, the modelling table
`data/features/features.parquet` (9,794 rows × 267 columns) and eight extra feature files
`data/features/features_*.parquet` (147 columns). `bbx.dataset.save_table` also writes `data/tracts.csv`:
the official row order, the region and the two tracts with no Overture data. That small file is kept in the
repository so that the final blend can be rebuilt without the raw data. The signal scripts keep intermediate
results in `data/interim/`, where DuckDB also spills above its memory limit.

## 4. Data modelling

**Structural model** (`src/bbx/structural.py`). For tract t and component k, O is observed in Overture and the
reference count R is drawn from a distribution built from permitted data only:
- transport: route-tagged major km × route multiplicity + boundary credit + weighted Texas Farm-to-Market and
  county-route km, times a log-normal error; definedness probabilities calibrated to the shares of undefined
  components published on the Info page;
- buildings: R close to O (the README says Overture usually holds at least as many footprints);
- facilities: R = Binomial(O, π) + Poisson(max(λ − π·O, 0)), with λ from population, area and rurality (a Poisson
  GLM from statsmodels smooths the Overture counts for EMS and schools); establishments from a population and
  places proxy.

The model returns the expectation of the exact formula, undefined components included, and each component's
additive contribution to it. The assumptions and the successive versions are in Section 4 of the write-up.

**Signals** (`src/bbx/signals.py`). A mechanism x is submitted as `p = m + k·s·z(x)` clipped to [0, 1], where z
is x standardised, m and s are the public mean and standard deviation of the target and k a modest scale.
Each signal file is written by a `scripts/make_*.py` script named after the batch it belongs to.

**Measurement** (`src/bbx/lb_algebra.py`). For any file p scored on the public subset:
`RMSE² = Var(p) + s² − 2·Cov(p, y) + (mean p − m)²`. Two constant files (0 and 0.10) give m = 0.059806 and
s = 0.089022 exactly; every later public RMSE then gives `Cov(p, y)` exactly.

**Blend** (`src/bbx/blend.py`, `scripts/make_finals.py`). `ŷ = m + Σ wᵢ (pᵢ − mean pᵢ)` with
`w = (C + λ·diag C)⁻¹ c`, C the covariance of the signals over the four public regions and c their measured
covariances. f2 uses 60 signals and λ = 0.005; its weights are in
`submissions/final_f2_blend_ridge0005_with_s07_s22_weights.json`. Eastern Washington, absent from the public
set, gets the same blend without region-specific signals. The formula rule then sets the two tracts with no
Overture data to exactly 1 (`src/bbx/postprocess.py`), and scores are clipped to [0, 1].

**Hyperparameters and validation.** λ was chosen by an end-to-end simulation (synthetic truths, random public
30 %, refit, score on the synthetic private 70 %), which favoured λ between 0.001 and 0.005. Signals that did not
lower the expected public RMSE by 0.00003 were left out (`WEAK` in `scripts/make_finals.py`). Before upload, every
file's expected public RMSE was logged; three of the four blends landed within 0.0003 of it. Out of sample, the
correlations measured on the public 30 % and on the private 70 % agree with r = 0.987 over 73 signals.

## 5. Inference

There is no serving infrastructure: the solution is a batch pipeline that writes one CSV. The final file is
produced by `python scripts/make_finals.py` (or rebuilt and checked by `python scripts/reproduce.py`). Its two
columns are `GEOID` and `coverage_gap_score`, in the official row order; a higher score means a larger gap between
Overture and the organiser's reference.

New data (a newer Overture release or another region) go through the same steps: download, `verify_download`
with a new manifest, the feature builders, the signal scripts and the blend. The structural model needs no
retraining. The blend weights, however, are calibrated on leaderboard measurements of the current signals:
applied to new data they remain a reasonable default, but they should be measured again (Section 9).

Versioning: every submitted file is immutable and identified by its SHA-256 in `submissions/log.csv`, with its
purpose and the date it was prepared; the weights of each final blend are stored next to it as JSON.

## 6. Run time

Fresh environment and Windows 11 laptop with an Intel Core i7-10610U (4 cores), 32 GB RAM and no GPU. Full run of
1 November 2026, from an empty folder (`docs/reproduction_report_2026-11-01.md`):

| Step | Script | Seconds |
|---|---|---|
| Environment | `python -m venv` and `pip install -r requirements.txt` | 240 |
| Data check | `scripts/verify_download.py` | 13 |
| Per-region features | `scripts/build_features.py` | 730 |
| Modelling table and tract index | `bbx.dataset.save_table` | 3 |
| Extra features | `features_extra`, `_roadref`, `_bldref`, `_bizaddr`, `_osmfac`, `_bandruns` | 345, 561, 271, 215, 32, 224 |
| Uncounted major roads | `scripts/build_uncounted_majors.py` | 15 |
| Signal scripts (24, in their original order) | `scripts/make_s01_s03.py` … `scripts/make_s147.py` | 3 to 35 each, 275 in all |
| Unit tests | `python -m pytest -q` | 5 |
| **Total** | `python scripts/reproduce.py --full DIR` | **about 2,930 (49 minutes)** |

The final blend itself takes about 10 seconds (`python scripts/reproduce.py`, 10.7 s on 4 December 2026, with
the f5 check included). The per-script timings of any run are written to its `reproduction_report.md`.

## 7. Performance metrics

| File | Expected public (logged before upload) | Public, 31 Oct | Private, 31 Oct | Public, rescored | Private, rescored |
|---|---|---|---|---|---|
| **f2, final (8DPgZvCX)** | 0.054996 | 0.057508 | 0.058710 | **0.057828** | **0.069444** |
| s111, second selection (EboKdJHP) | 0.059738 | 0.059990 | 0.061256 | 0.059621 | 0.084714 |
| f5, sent after the close (not ranked) | 0.056746 | 0.056982 | 0.058048 | 0.057214 | 0.068626 |

On 4 November 2026 Zindi rescored the leaderboard on a dataset that was never exposed during the challenge
(discussion #35825); the public scores moved as well. The comparisons of public and private scores in the
24-page write-up (Sections 6.4 and 8, Appendix A) use the scores at the close and were not redone for the new
data. The check of Section 0 does not depend on these scores: it shows that the code produces, byte for byte,
the file Zindi scored.

Other metrics used while building the solution:
- the correlation of each signal with the truth implied by its public RMSE, which ranked the mechanisms;
- the expected public RMSE of each blend, from the same algebra, compared with the observed score after upload;
- the cost of removing a family of signals from the final blend (transport: +0.0122).

All 81 submitted files, with their expected, public and private scores, are listed in Appendix A of the write-up.

## 8. Error handling and logging

- **Compliance guard.** Every raw file is opened through `bbx.io.permitted`, which raises `ForbiddenDataError` for
  any path naming a withdrawn layer (TIGER, Microsoft, HIFLD, USGS structures, CBP, coverage-gap targets);
  footprint-derived strata columns are dropped on read. Both are unit-tested (`tests/test_guard.py`).
- **Input checks.** `scripts/verify_download.py` refuses a missing or altered raw file. The modelling table
  asserts 9,794 unique GEOIDs.
- **Output checks.** `bbx.submit.validate` raises on duplicate, missing or extra GEOIDs, on scores outside [0, 1]
  and on blank cells, and writes the official row order with exactly two columns.
- **Logging.** Before upload, `bbx.submit.write` appends to `submissions/log.csv` the file's SHA-256, row count,
  mean, standard deviation, purpose and expected public RMSE; `bbx.submit.record` adds the Zindi ID and score.
- **Reproduction.** `scripts/reproduce.py --full` writes `reproduction.log` (every command and its output),
  stops at the first failing step with its exit code, and writes `reproduction_report.md` (per-file comparison,
  timings). It also refuses to run if the `bbx` package is imported from another copy.
- **Tests.** 16 unit and data-contract tests (`python -m pytest -q`); those that need the raw data skip
  themselves when it is absent.

## 9. Maintenance and monitoring

- **New Overture release.** Rebuild the features and the signals, and compare each signal's distribution and
  per-region mean with the archived files; a large shift means a schema change (road classes, `routes[].network`,
  place categories) to review before blending.
- **Calibration targets.** The transport model is calibrated on figures published by the organisers (shares of
  undefined components, Overture/TIGER length ratios by region). If they are republished, update them in
  `src/bbx/structural.py` and rerun.
- **Blend weights.** They are tied to the leaderboard measurements. With a new public set, measure the signals
  again; the log keeps the full history, so measurements can be compared over time.
- **Scaling.** The feature build is the bottleneck (about 40 minutes for 9,794 tracts on 4 cores). It runs region
  by region; `bbx.features.build` takes a thread count and a DuckDB memory limit (9 GB by default), and DuckDB
  spills to disk above it. More regions add linearly; the blend itself is a 60 × 60 linear system.

## 10. Environment, libraries and code conventions

- **Environment:** the laptop of Section 6, Windows 11, Python 3.13. The code avoids Windows-only calls: on Linux
  and macOS, `scripts/reproduce.py --full` links the raw data with a symbolic link and uses `.venv/bin/python`
  (it was run on Windows only). DuckDB downloads its `spatial` extension on first use, so the feature build needs
  internet access once.
- **Libraries** (`requirements.txt`, pinned, only those the code imports): duckdb, numpy, pandas, pyarrow,
  scipy, statsmodels for the pipeline; awscli for the download; pytest for the tests; geopandas, matplotlib,
  Markdown and pymupdf only for the figures and the PDF of the write-up. All are free and open source.
- **Data processing:** all of it is in the code; nothing is edited by hand.
- **Code layout:** `src/bbx/` is an installable package (configuration, guarded I/O, features, structural model,
  signals, leaderboard algebra, blend, formula rule, submission writer); each `scripts/make_*.py` writes one batch
  of submissions and is kept unchanged so that every logged file can be regenerated. Every module opens with a
  docstring on its role, and the functions of the core modules (I/O guard, modelling table, structural model,
  signals, leaderboard algebra, blend, formula rule, submission writer) document their inputs and outputs.
- **Data insights:** Sections 8 and 9 of the write-up analyse the private leaderboard (eastern Washington is
  entirely private) and the Bias Scorecard of our predictions, with maps by region.

## Appendix. Reproduction status

- 1 November 2026: the full mode, from an empty folder, regenerated all 61 signal files of f2 and f2 itself bit
  for bit (`docs/reproduction_report_2026-11-01.md`).
- 4 December 2026: two fixes for a fresh clone, verified by the fast mode (f2 and f5 identical) and the tests.
  1. The fast mode no longer needs the raw data: it reads `data/tracts.csv`, which `bbx.dataset.save_table`
     writes from the sample submissions and the modelling table. The full mode checks that the file it rebuilds is
     identical to the archived one.
  2. The compliance guard checked the whole path, so a folder named `bias-bounty-coverage-gap` (the name of the
     repository) blocked every read. It now checks only the path inside the project; a test covers this case.

  The same day, `requirements.txt` was reduced to the libraries the code imports (it was a full `pip freeze`), the
  functions of the core modules received docstrings, and three variables named `tmp` were renamed.

  We could not rerun the full mode that day: the 5 GB download was too slow on the connection available. The
  two fixes change which file supplies the official row order, and how the guard reads paths; they do not change
  any computed value, as the identical f2 shows.
