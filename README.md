# Operational State Monitoring on washing machines (LARCO)

> The full study. For a short version that runs the same lifecycle on 19 cycles, see
> the [quickstart](https://github.com/archetypeai/operational-state-monitoring-agent-example-larco-quickstart).

> **Agent Lifecycle 2.0:** Stages 6–9 run on projects, packages, deployments and
> sessions; bundles and instances are being removed from the platform. What changed,
> and how to move your own scripts: [MIGRATION.md](MIGRATION.md). Rerun that way
> (Stages 4c–9, on dev and on staging), the results below came out the same; the
> comparison is in [MIGRATION.md](MIGRATION.md#results).

## TL;DR

- **What:** an OSM agent that labels each 2.56 s window of a washing machine's
  vibration as **`fill`**, **`wash`**, **`spin`** or **`drain`**, using frozen
  Omega 1.5 embeddings and the platform's kNN.
- **Data:** LARCO (CC BY 4.0). It's trained and tested on one healthy Becken
  BWM5381IX (new settings in test), then delivered to a second, faulty unit of
  the same model.
- **The model:** window 512, step 512, k 31, cosine, uniform, from a 16-trial
  search on the Optimize API.
- **Compared with:** a vibration-level baseline ("the bar": per-channel RMS
  with kNN), on the same windows at every stage.

| stage | Omega | bar | margin | Omega spin | bar spin |
|---|---|---|---|---|---|
| validation, all 21 cycles | 0.7562 | 0.7511 | +0.005 | 0.64 | 0.66 |
| **test, 18 new-setting cycles (once)** | **0.7537** | 0.7365 | **+0.017** | 0.64 | 0.66 |
| **delivery, 106 cycles of the faulty unit** | **0.7008** | 0.6927 | **+0.008** | 0.55 | 0.66 |

(macro-F1 over the four states)

- **Omega leads the bar at every stage,** by a small margin.
- **Omega is clearly better on drain** (0.51 against 0.38 on delivery) and
  **weaker on spin,** most of all on the second unit. becken-flt spins harder,
  and Omega's spin falls to 0.55 while the loudness-based bar holds at 0.66.
- **Heating was dropped as a state:** vibration can't tell it from wash.
- **Reproduced on a second deployment** (Stages 4b–7, from scratch): every number
  in the table above came out the same, and 5 of the 432,999 test and delivery
  windows were predicted differently.

> **Licence:** the code is Apache-2.0; the data is CC BY 4.0, so commercial use and
> redistribution are allowed with attribution. See [Licence](#licence) and
> [Data attribution](#data-attribution).

## The scenario

- A customer shares labelled cycles from **one washing machine**, the healthy
  **Becken BWM5381IX** (`becken`, 93 cycles).
- We report how the agent does on **settings of that machine it has never
  seen** (the test).
- We then run it over a **second unit of the same model** (`becken-flt`, 106
  cycles) with its labels hidden, and score the predictions afterwards
  (the delivery).

Two things to keep in mind:
- **The dataset marks becken-flt as faulty,** without saying what the fault
  is. It never informs any choice here, so its delivery score is the
  cleanest "machine the model has never seen" number.
- **The test is the weaker of the two:** new settings of the same machine, not
  a new machine. Both numbers are reported side by side.

**The model sees only the 9 vibration channels.** The dataset also records
power, water flow, temperatures and more at 1 Hz. But the labels are derived
from exactly those readings (heating ≈ 1.7 kW of power; fill and drain ≈
water flowing in and out), so as inputs they would give the answer away. They
are kept for analysis only. Nothing but a clip-on accelerometer is needed: no
access to the machine's controller.

### How becken's cycles are split

becken's 93 cycles form **58 setting groups** (program × wash temperature ×
load):
- **cotton and eco groups** are a pair of near-twins, the same setting run in
  a 16 °C room and a 32 °C room;
- **the other 11 programs** were run once each, in a 25 °C room.

**Whole groups** are assigned at random to library, validation or test,
stratified by family, so no twin can land on both sides:

| role | groups (cotton / eco / other) | cycles |
|---|---|---|
| library | 34 (16 / 4 / 14) | 54 |
| validation | 13 (6 / 2 / 5) | 21 |
| test | 11 (6 / 1 / 4) | 18 |
| delivery | all of becken-flt | 106 |

The seed was fixed before any download and is never re-rolled; the draw is in
`data/split.json`. One test cycle, `cold_cotton_40_2`, was already seen in
exploration, so it is also reported on its own line.

### What each role's files are

| role | cycles | files | windows at 1024 / 1024 | labels | used in |
|---|---|---|---|---|---|
| library (training) | 54 becken | **4, one per state** | 1,600 (400 per state) | the state, by filename | 4b: every trial |
| validation | 21 becken | 25 | 38,907 | `label` column | 4b: the **6 search cycles** only; 4c: **all 21** |
| test | 18 becken | 23 | 33,787 | `label` column | 5: scored once |
| delivery | all 106 becken-flt | 122 | 182,672 | none (held back in `delivery_labels/`) | 6: run; 7: scored against the held-back labels |

- **The library.** Each state's file holds its 400 windows as continuous
  pieces from all its cycles, in time order with real timestamps. Jumps fall
  only between pieces, at whole-window boundaries. That keeps the
  optimization config under the platform's 1 MiB limit; in training, any
  window across a jump is skipped.
- **Validation, test and delivery** stay **one continuous file per recording
  segment**. A single scored window across a time jump would fail the whole
  trial or eval.
- **The 6 search-validation cycles** were fixed by a rule set before any
  scoring: spread across settings, each room twice, all four states in each.
  They are `cold_cotton_0_2`, `hot_cotton_40_11`, `hot_cotton_60_2`,
  `cold_eco_40-60_11`, `warm_fast-45_40_2` and `warm_mix_40_0`. The other 15
  are used once, to confirm the search's finalists.
- **Three cycles are also reported on their own lines:**
  - **Test, becken `cold_cotton_40_2`:** seen during exploration.
  - **Delivery, becken-flt `cold_cotton_40_2`:** seen during exploration too.
  - **Delivery, becken-flt `cold_cotton_30_4`:** vibration for only 42% of
    the cycle; kept, and acknowledged in Stage 1a.

## The states

| state | share of time | what the machine is doing | what the accelerometer sees |
|---|---|---|---|
| `fill` | 5% | water entering; the motor is off (~7 W) | about 1.5–2× wash's median level, likely water rushing through the valve and pipes |
| `wash` | 83% | drum tumbling back and forth, with ~10 s pauses | a slow, reversing pattern, quiet during the pauses |
| `spin` | 9% | steady high-speed rotation to extract water | a strong, steady tone, ~8× wash's level |
| `drain` | 3% | the pump emptying the drum, without spin | about 2.5× wash's level, in short bursts (median ~5 s) |

(Shares are of becken's 257 hours.)

- **Source of the labels:** the machine's own power and water sensors, at
  1 Hz, not a human annotator. Each second maps to one state, first match
  wins:
  1. `spin`: `centrifuge_label`, also while draining;
  2. `fill`: `water_label == 1`;
  3. `drain`: `water_label == -1`, or `2` (water in and out at once);
  4. `wash`: everything else, including the pauses.
- **Heating is not a state.** The heater (`heating_label`, ~1.7 kW, 8% of the time) runs while the
  drum washes, often in short thermostat bursts, and vibration can't tell it apart from
  wash: held-out cycles scored balanced accuracy 0.62, where 0.5 is chance. Its seconds take their drum/water state, almost always
  `wash`. It was a fifth state until the first search showed this: every trial
  mislabelled most wash as heating.
- **Expected hard pairs:**
  - **drain vs its neighbours:** its runs are short;
  - **the soft edges around spin:** a loud 2–3 minute pre-spin phase is
    labelled wash or drain, and the spin label starts quietly. **The labels
    are kept as the dataset gives them** (no guard band), so every score here
    includes these windows, roughly 5% of each cycle.
- **No "idle" state:** inside a recorded cycle the drum never rests for more
  than about a minute. The pauses between tumbles are part of `wash`.

## Why this dataset: the exploration

This is exploration, not the pipeline, and it used three states (fill / wash / spin, dropping heating and drain): one cycle per unit (cotton, 40 °C,
2 kg), train on one unit, test on the other, 1,565 windows of 5.1 s, pooled
macro-F1. The Omega 1.5 embeddings were computed locally, with global
normalisation fitted on the training unit.

| method | macro-F1 | fill | wash | spin |
|---|---|---|---|---|
| RMS level (a threshold) | **0.86** | 0.69 | 0.95 | **0.95** |
| FFT band-power kNN | 0.70 | 0.57 | 0.88 | 0.65 |
| Omega 1.5 kNN | 0.83 | **0.92** | 0.90 | 0.66 |

- **Omega does what a threshold cannot on `fill`.** Fill vs wash is a
  difference in motion pattern, not loudness. The threshold calls 64 of
  becken's 78 fill windows wash; Omega gets 67 right.
- **Omega loses `spin`, trained on becken and scored on becken-flt** (the
  delivery direction): 159 of 183 spin windows go to wash. becken-flt spins roughly
  twice as hard, so its spin windows likely fall outside the training range
  after becken's normalisation. The delivery bore out the drop (spin 0.55,
  against the bar's 0.66); the cause is still a hypothesis.
- **The pipeline didn't bear out the `fill` result.** With four states, the
  library's 54 cycles and the platform's kNN, the level baseline scores fill
  0.93 and Omega 0.89 (15 unseen validation cycles, Stage 4c). The exploration
  was one cycle per unit and three states.
- **Adding the RMS features to Omega's reached ~0.93,** but the weight was
  chosen after seeing the results. The platform's classifier is a kNN over
  embeddings only, so the pipeline cannot use that combination.

**Normalisation: global.** Every file is z-scored with the library unit's
per-channel statistics. This is the setup that lost
`spin` in exploration, in the becken → becken-flt direction, and the delivery
score (Stage 7) shows it again. Per-unit scaling (label-free) might help; it
isn't tried here.

**How Omega is judged:** against the bar, a vibration-level baseline, on the
same windows at every stage: macro-F1 over the four states, and spin F1 on its
own. Each window/step pair has its own bar (at 1024 / 1024, 0.7285 macro-F1 and
spin 0.61 on the 6 search cycles). The margin is reported with no pass/fail
threshold.

Omega leads the bar at every stage, by 0.005–0.017. Its spin F1 is close to the
bar's on becken (0.64–0.65 against 0.64–0.66), and well below it on the second unit:

| stage | Omega | bar | margin | Omega spin | bar spin |
|---|---|---|---|---|---|
| 4b, 6 search cycles | 0.7547 | 0.7406 | +0.014 | 0.65 | 0.64 |
| 4c, all 21 validation | 0.7562 | 0.7511 | +0.005 | 0.64 | 0.66 |
| 5, test (18 cycles) | 0.7537 | 0.7365 | +0.017 | 0.64 | 0.66 |
| 7, delivery (106 becken-flt cycles) | 0.7008 | 0.6927 | +0.008 | 0.55 | 0.66 |

A production run on 2026-12-28 gave 0.7560, 0.7538 and 0.7007 for 4c, 5 and 7: a few
windows changed state with the platform, not the scripts
([MIGRATION.md](MIGRATION.md#production-2026-12-28-and-29)).

## What your data needs

The platform's rules, and how this example meets them:

| requirement | here |
|---|---|
| A CSV with a timestamp column and numeric channels | 9 accelerometer channels (3 triaxial sensors: back, side, top) |
| Windows of 16–1024 samples | 512 at 200 Hz = 2.56 s, the chosen window (256 and 1024 also searched in Stage 4b) |
| Training data as one state per file | Stage 2 cuts the library cycles into single-state files |
| Continuous validation and test files, labelled by a column | one file per continuous stretch, cut at vibration gaps |
| Regular sampling | the raw vibration jitters at 200–212 Hz, so Stage 1b resamples to 200 Hz |

## The pipeline

```
Zenodo ─> 0 split + download ─> 1a preflight ─> 1b prepare ─> 1c preflight ─> 2 role files ─> 3 preflight
                                                                                                    │
 7 score delivery <─ 6 deliver to becken-flt <─ 5 test once <─ 4c confirm <─ 4b Omega search <─ 4a the bar
   (held-back labels)   (package, unlabelled)   (Evals API)   (all 21 val.)   (Optimize API)   (threshold, FFT)
                                 │
                                 └─> 8 serve (a serving session): a window per query, checked against Stage 6
                                                └─> 9 the app (app-serving/): the same, live in a browser
```

Each preflight is a step of its own. It is read-only, prints PASS / WARN /
FAIL per check, and the next stage will not run while any check FAILs.

## Run it yourself

Everything runs from the repo root on macOS or Linux. Every stage is safe to
re-run: it overwrites its own outputs and nothing else.

### Setup (once)

```sh
git clone https://github.com/archetypeai/operational-state-monitoring-agent-example-larco.git   # needs Git LFS (brew install git-lfs)
cd operational-state-monitoring-agent-example-larco
python3 -m venv .venv
source .venv/bin/activate          # every later command assumes this
pip install -r requirements.txt    # numpy, pandas, pyarrow (Parquet), scipy (the resampling spline), the official python client
cp .env.example .env               # only needed from Stage 4b on (platform API key)
```

Stage 0 is stdlib-only; Stages 1a–1c need the packages above.

**Switching deployment** (set `ATAI_API_KEY` and `ATAI_API_ENDPOINT` in `.env`)
needs nothing else. The `osm` blueprint is resolved by
its key on each deployment, the upload cache is kept per deployment, and every result
and state file in `fit/out/` records its endpoint: `test.py` only picks this
deployment's Stage 4c result, and `test.py` and `deliver.py` refuse to resume another
deployment's run. To start a deployment from scratch (Stages 4b–8), move `fit/out/`
aside and keep two things: the bar's results, which are local and the same on every
deployment, and the upload cache, which saves re-uploading what this deployment
already has (the delivery alone is 15 GB):

```sh
mv fit/out fit/out-prod-1001          # any name
mkdir fit/out && cp fit/out-prod-1001/bar_*.json fit/out-prod-1001/uploads.json fit/out/
```

Then run Stages 4b, 4c, 5, 6, 7 and 8 as below. Give the optimizations a name that
says which run they belong to (`--name "LARCO Stage 4b four states (dev 1017)"`).

### Shortcut: skip Stages 0–3 with the packed role files

The role files Stage 2 builds (`data/roles/`, 25.45 GB) are in the repo, packed as
tar.xz parts in Git LFS under `data/archives/`: 4.45 GB, about 6× smaller. So Stages 4–7
can run without downloading or preparing anything:

```sh
git lfs pull                                   # fetches data/archives/ (skip if the clone already did)
python prep/archive_roles.py --unpack          # checks SHA256SUMS, rebuilds data/roles/ (both archives)
python prep/preflight_roles.py                 # Stage 3, to confirm: RESULT: PASS
```

Stage 3 then warns on two checks, `one state` and `scaling`: they compare the role
files with `data/prepared/`, which only Stage 1 makes. The other checks run as
usual, and the result is still `PASS`.

There are two archives, so you can fetch only what you need:

| archive | holds | size | for |
|---|---|---|---|
| `roles_core` | library, validation, test, `manifest.json`, `zscore_stats.json` | 1.27 GB, 2 parts | Stages 4–5 |
| `roles_delivery` | delivery, delivery_labels | 3.18 GB, 4 parts | Stages 6–7 |

For Stages 4–5 only: `git lfs pull --include "data/archives/roles_core*"`, then
`python prep/archive_roles.py --unpack --only core`. Stage 3 checks every
role, so it will flag the missing delivery files; skip it in that case.

Unpacking needs about 26 GB free. To repack after rebuilding Stage 2:
`python prep/archive_roles.py --pack --background` (about 20 min).

### Stage 0: split and download (skip if `data/raw/` is already complete)

```sh
python prep/split.py                    # a few seconds; writes data/split.json from the archive listing
python prep/download.py                 # label CSVs for both units, ~230 MB, ~2 min
python prep/download.py --vibration --background   # vibration, 4.5 GB, ~35 min, detached
tail -f data/download.log               # resumable, one line per file downloaded
```

- **What you should see:** `split.py` prints library 34 groups / 54 cycles,
  validation 13 / 21, test 11 / 18, delivery 106 cycles, seed 20260928.
  The seed is fixed, so every run gives the same split.
- **Downloads resume:** they skip files already present at the right size,
  and retry Zenodo's rate limit. `--background` relaunches the command under
  `nohup` (it keeps going if the terminal closes) and, on macOS,
  `caffeinate -i` (the Mac doesn't sleep until it ends); the last log
  line is `done: … downloaded, … already present`.
- **Check it's complete:** `ls data/raw/vibration | wc -l` shows 199.

Stages 1a–1c run in order. 1b won't start while 1a has a blocking FAIL,
and 1c won't start until 1a and 1b have run (and 1a has no blocking FAIL).
The three preflights (1a, 1c and 3) are read-only. They print one line per
check with its PASS / WARN / FAIL counts, then every cycle behind a WARN or
FAIL, then a final `RESULT:` line. The exit code is 0 on PASS and 1 on a
blocking FAIL; an acknowledged FAIL (`prep/acknowledged.py`) doesn't block.

### Stage 1a: preflight the raw cycles

```sh
python prep/preflight_raw.py         # ~30 s
```

**What it does:** checks every one of the 199 cycles against what later
stages assume:
- files present, and matching `data/manifest.json`;
- schema and label values;
- label timeline;
- vibration rate and gaps;
- glitches, flat or clipped channels;
- fill and spin present;
- coverage;
- label/vibration alignment at spin ends.

It also measures, per cycle, the recording date, seconds per state and the
vibration level in each state.

**What you should see:**
- **The last line:** `RESULT: PASS, no blocking failures (1 acknowledged,
  listed above). Stage 1b may run.`
- **WARN counts:** label timeline 3, vibration rate 21, glitches 1, channels
  34, states 1, coverage 1, alignment 7.
- **The one FAIL:** becken-flt `cold_cotton_30_4` coverage (42.2%), tagged
  `[acknowledged: …]`.
- **The per-state summary (median level):** becken fill 0.0131 g (5% of the
  time), wash 0.0065 (83%), spin 0.0534 (9%), drain 0.0160 (3%); becken-flt
  fill 0.0182, wash 0.0062, spin 0.0841, drain 0.0118. Recorded 2023-05-23 .. 08-20 (becken) and
  2023-08-21 .. 12-18 (becken-flt).

**Writes:** `data/preflight_raw.json`: every check for every cycle, plus the
dates, seconds and vibration level per state, clock offsets and spin-end
offsets.

### Stage 1b: prepare (200 Hz grid, one state per row)

```sh
python prep/prepare.py               # ~80 s, writes 4.9 GB
```

**What it does, per cycle:**
1. Cuts into segments at vibration gaps over 1 s and label gaps over 1.5 s.
2. Removes impossible raw samples (beyond ±2.2 g).
3. Resamples each segment onto an exact 5 ms grid by cubic spline, rounded
   to 1e-4 g.
4. Gives every row the state of its label second.
5. Drops segments shorter than one window (1,024 rows).

Only the 9 vibration channels are kept.

**What you should see:** one line per cycle as it finishes, in a varying
order (the cycles run in parallel), then `199 cycles, 372,231,085 rows,
4.86 GB; report …/data/prepare_report.json`. becken-flt
`cold_cotton_30_11` is cut into 8 segments; 16 other cycles into 2–5.

**Writes:**
- `data/prepared/<cycle>.parquet`: `timestamp` (UTC, exact 5 ms), the 9
  channels in g (float32), `state`, `segment`;
- `data/prepare_report.json`: segments, rows, glitches removed and seconds
  per state, per cycle.

### Stage 1c: preflight the prepared files

```sh
python prep/preflight_prepared.py    # ~45 s
```

**What it does:** checks every prepared file:
- columns and types;
- the exact 5 ms grid;
- values finite and within ±2.2 g;
- only the four states;
- no segment shorter than one window;
- ≥ 80% of the labelled seconds kept.

It then re-derives Stage 1b's claims from the raw files:
- every row's state against the four-state rule;
- a tone test (10 / 23 / 46 Hz) through Stage 1b's resampler, on the cycle's
  own raw timestamps.

**What you should see:**
- **The last line:** `RESULT: PASS, no blocking failures (1 acknowledged,
  listed above). Stage 2 may run.`
- **Passing on all 199 cycles:** file, columns, grid, values, states and
  state match.
- **Resampling:** 191 pass, 8 warn. These are cycles with a slowly recorded
  stretch, where 23 Hz keeps 84–86%.
- **Coverage:** the same acknowledged FAIL as Stage 1a.
- **Prepared hours per state:** library fill 7.1, wash 127.7, spin 13.6,
  drain 5.3; validation 2.5 / 46.4 / 4.6 / 1.8; test 2.4 / 39.1 / 4.9 / 1.7;
  delivery 14.3 / 210.4 / 24.0 / 11.2.

**Writes:** `data/preflight_prepared.json`: every check for every cycle, plus
the tone-test results.

### Stage 2: build the role files

```sh
python prep/build_roles.py           # ~4.5 min, writes 25.45 GB to data/roles/
```

**What it does:**
1. Computes each channel's mean and std over the 54 library cycles only
   (global normalisation).
2. Draws the library: 400 windows per state, spread evenly across the
   library cycles that have the state and evenly spaced within each, one
   continuous single-state file per stretch.
3. Writes validation, test and delivery as whole cycles, one continuous file
   per segment. Delivery files carry no label; their labels go to
   `delivery_labels/` instead.

Every file starts with `timestamp` (epoch seconds, 3 decimals), then the 9
channels z-scored with the library statistics (4 decimals). Validation and
test files end with a `label` column.

**What you should see** (the order of lines is fixed):
```
z-score stats from 54 library cycles, 110,644,180 rows
library: 4 files (one per state, 1600 pieces), windows per state {'fill': 400, 'wash': 400, 'spin': 400, 'drain': 400}
validation: 25 files from 21 cycles, 38,907 windows
test: 23 files from 18 cycles, 33,787 windows
delivery: 122 files from 106 cycles, 182,672 windows
```
The last line reports the total size, 25.45 GB (about 3.5 GB of it is the delivery labels).
The library is 4 files, one per state. Each holds its state's 400 windows as
1,600 continuous pieces in all (adjacent chosen windows form one piece), in
time order with real timestamps: forward jumps only between pieces, always
at a 1,024-row boundary.

**Why 4 files and not one per piece:** an optimization with more than ~1,500
training files never runs (see "Platform behaviour worth knowing"), and
training files tolerate jumps between pieces (the gap probe). The manifest
lists every piece's cycle, start and length.

**Writes** (`data/roles/`):

| path | what it holds |
|---|---|
| `library/<state>__library.csv` | one file per state: its pieces in time order; the manifest lists each piece |
| `validation/<cycle>__seg<N>.csv` | continuous, with `label`; the manifest's `search_validation` lists the 6 search cycles |
| `test/<cycle>__seg<N>.csv` | continuous, with `label` |
| `delivery/<cycle>__seg<N>.csv` | continuous, no label |
| `delivery_labels/<cycle>__seg<N>.csv` | the held-back `timestamp,label` for delivery |
| `zscore_stats.json` | the library statistics used for every file |
| `manifest.json` | every file with its cycle, rows, windows and seconds per state; the library draw |

Re-running rebuilds each role's folder from scratch. `--roles library test`
limits it to some roles; `--only <cycle>.csv` to some cycles, for a quick
check.

### Stage 3: preflight the role files

```sh
python prep/preflight_roles.py       # ~2 min, reads all 25.45 GB
```

**What it does:** checks every file against the platform's rules:
- header and timestamp format;
- an exact 5 ms timeline;
- finite values and whole windows;
- validation and test labels only from the four states;
- each library file one state in every piece, matching the prepared data, with
  time jumps only between pieces at 1,024-row boundaries;
- each delivery file unlabelled, with a matching held-back sidecar;
- values scaled with the library statistics (spot-checked).

Then it checks the roles:
- the manifest matches the disk;
- no cycle or setting group in two roles;
- the statistics come from the library cycles only;
- the library holds exactly 400 windows per state;
- every scored set contains all four states: validation (all 21 cycles and
  the 6 search cycles), test and delivery. The platform scores a missing
  state as F1 = 0.

**What you should see:** every check `PASS`. That's header, timeline, values,
windows and scaling on 174 files each; held-back labels 122; one state 4,
checked piece by piece; labels 48; and the whole-role checks. Then

```
Windows per role:
  library        4 files     1,600 windows
  validation    25 files    38,907 windows
  test          23 files    33,787 windows
  delivery     122 files   182,672 windows
...
RESULT: PASS, no blocking failures. Stage 4 may run.
```

**Writes:** `data/preflight_roles.json`: every check for every file and
role, including the hours per state of each scored set.

### Stage 4a: the bar

```sh
python fit/baseline_bar.py           # ~90 s, local, no platform time
```

**Why a bar:** the example tests whether frozen Omega embeddings recognise machine
states better than simple signal features. So the bar keeps everything else the
same as Omega's run: the same library windows (cut within the same pieces), the
same validation windows labelled by their last row, the same classifier (kNN), the
same platform-style macro-F1, and the same choice of setting on the 6 search
cycles. What's left to differ is the representation: Omega's embedding against a
hand-made feature.

| features | what it is | why |
|---|---|---|
| **level** | per-channel log RMS of the window, mean removed: 9 numbers | what a **threshold** uses: "how loud is each sensor". Exploration found an RMS threshold already scored 0.86 on 3 states, so this is the baseline most likely to be hard to beat |
| **fft** | per-channel log power in 16 log-spaced frequency bands, each window standardised first: 144 numbers | the classic hand-crafted vibration feature. Standardising removes loudness, so it measures **shape** (which frequencies), not level. It tests whether spectral shape alone does as well as Omega |
| **level+fft** | both: 153 numbers | the strongest simple combination: loudness plus spectrum |

The features are z-scored on the library before kNN, so no one feature dominates
the distances.

**How to read it:** level wins at every window/step pair. On this machine
loudness separates the states well (spin is loud, fill and drain are medium, wash
is quiet), and adding FFT's 144 dimensions dilutes level's 9 in the kNN distance.
So the bar is effectively a loudness classifier. That's what makes the comparison
informative: Omega beats it on drain, which loudness alone can't place, and loses
on spin, where loudness is exactly the right cue.

**What it does:** scores simple baselines on the role files the way the
platform scores Omega:
- windows of 1,024 rows at step 1,024, labelled by their last row;
- macro-F1 over all four states;
- level (per-channel RMS, what a threshold uses), FFT band power, and both,
  each with kNN over a grid of k and distance;
- the best setting picked on the 6 search cycles, then reported on all 21.

**What you should see:** 24 grid lines, then the best setting on the 6 search
cycles and each feature set's best, scored on all 21:

```
best on the 6 search cycles: level k=15 l2, macro-F1 0.7285
  level     k=15  l2  search 0.7285  all 21: 0.7405  fill 0.93  wash 0.95  spin 0.63  drain 0.45
  fft       k=15  l1  search 0.6177  all 21: 0.6041  fill 0.47  wash 0.90  spin 0.57  drain 0.47
  level+fft k=15  l1  search 0.6989  all 21: 0.6973  fill 0.74  wash 0.94  spin 0.63  drain 0.47
```

(The five-state best was 0.5455, with heating at 0.19.)

**Every window/step pair of the search** needs its bar for `fit/compare_bar.py`.
All 9, detached (an hour or more; the step-256 pairs are the slow ones):

```sh
nohup caffeinate -i bash -c 'for w in 256 512 1024; do for s in 256 512 1024; do
  python -u fit/baseline_bar.py --window $w --step $s; done; done' > fit/out/bars.log 2>&1 &
tail -f fit/out/bars.log
```

**Writes:** `fit/out/bar_validation_w1024_s1024.json`: every grid setting's scores
and confusion matrix, and the best settings on all 21 cycles per cycle.
`--window W --step S` computes the bar for another window/step pair,
written to `bar_validation_w<W>_s<S>.json` (512 / 512 takes ~8 min).

### Stage 4b: Omega on the Optimize API

```sh
python fit/optimize.py --pool full --allow-gaps --max-trials 16 --dry-run      # the plan; no uploads, no jobs
python fit/optimize.py --pool full --allow-gaps --max-trials 16 \
    --name "LARCO Stage 4b four states" --background fit/out/optimize_4states.log
tail -f fit/out/optimize_4states.log
```

This is the run behind the results: a
16-trial random search over the full pool, about 3.5 hours (1.0 h on Dev on 2026-10-17). With no flags,
`python fit/optimize.py --background` runs a single measurement trial
(window 1,024, step 1,024, k 5, l1), logging to `fit/out/optimize.log`.

**What it does:** only the platform. It needs no baseline.
1. Uploads the 4 library files and the 6 search-validation files once.
   The ids are cached in `fit/out/uploads.json`.
2. Creates an optimization on the `osm` blueprint. Each library file
   is a training example labelled by its state; each search file is scored
   on its `label` column.
3. Polls until the trials finish.
4. Prints each trial's macro-F1, F1 per state, windows scored and minutes,
   flags configurations sampled twice, and reports trial time as a fixed
   cost plus a cost per 1,000 windows (trials run one after another; ours
   measured ≈ 11 min + 0.09 min per 1,000 windows; on Dev on 2026-10-17,
   ≈ 1.8 min + 0.10 min per 1,000 windows).

**The search space** is the product of the values given, by flag or with
`--pool full`:

| parameter | `--pool full` values |
|---|---|
| window | 256, 512, 1024 |
| step | 256, 512, 1024 |
| k | 1, 3, 5, 7, 9, 15, 21, 31 |
| metric | `l1`, `cosine` |
| weights | `uniform`, `distance` |

That's 288 configurations. With `--max-trials` below that, the platform
samples: a random search. The draw can't be seeded, so a rerun scores a
different 16; any setting two draws share scores the same.
- **Step > window** skips records, so it needs `--allow-gaps`.
- **The default is one trial:** window 1,024, step 1,024, k 5, l1.
- **If the poller dies,** the run carries on at the platform: collect it with
  `--resume opt_…`.

**What you should see:** the per-pair window counts (e.g. `window 512, step 512:
library 4 files / 3,200 windows kept; validation 6 files / 20,682 windows`),
`16 trial(s) of a 288-point space (random search)`, the upload (10 files,
1,054 MB), `optimization opt_… created`, then a status line as each trial
finishes, about every 12–15 minutes. At the end it prints every trial ranked
by macro-F1. In our run the best was #7, `w=512 step=512 k=31 cosine uniform
macro-F1 0.7547  fill 0.91  wash 0.95  spin 0.65  drain 0.51`. The platform
samples the 16 configurations, so a new run draws different ones.

**Writes:** `fit/out/optimize_<optimization id>.json`: the optimization, every
trial and the summary.

### Stage 4b, optional: compare the trials with the bar

```sh
python fit/compare_bar.py            # every optimization saved in fit/out/
```

For each trial, it loads the bar computed on the same window/step and
cycles. It shows the macro-F1 margin over the bar and the spin difference,
ranked by margin; there's no pass/fail threshold. For a window/step with no bar yet, it
prints the `fit/baseline_bar.py --window … --step …` command to compute
one. This step is separate so that the Optimize step works for someone with
no baseline at all.

**What you should see** after Stages 4b and 4c: 17 rows, the 16 search trials
(`6 search`) and the Stage 4c confirmation (`all 21`, margin +0.0051). The top row is
`6 search w=256 step=1024 k=21 cosine distance macro-F1 0.7537 … | bar 0.7236 (spin 0.62)  margin +0.0301  spin +0.03`.
Earlier runs scored on five states aren't in `fit/out/`, so they aren't read.

**Writes:** `fit/out/compare_bar.json`.

**Long runs:** every script that can run for many minutes (`prep/download.py`,
`fit/probe_timestamps.py`, `fit/optimize.py`, `fit/test.py`, `fit/deliver.py`)
takes `--background [LOG]`. It
relaunches the same command under `nohup` and, on macOS, `caffeinate -i`,
prints the pid and the `tail -f` / `kill` commands, and writes all output to
LOG.

### Stage 4c: confirm on all 21 validation cycles

```sh
python fit/optimize.py --windows 512 --steps 512 --k 31 --metrics cosine --weights uniform \
    --validation all --upload-jobs 3 --name "LARCO Stage 4c confirm" --background fit/out/confirm.log
python fit/compare_bar.py            # compares it with the bar on all 21 cycles
```

**What it does:** scores the chosen setting once on **all 21 validation
cycles** (25 files): the 6 search cycles plus the other 15. That checks the
search didn't pick a setting that only suits the six. It runs before the test,
so the test stays untouched.
- **The chosen setting:** four-state search trial #7 (512 / 512, k 31, cosine,
  uniform), the highest score on the 6 search cycles, 0.7547. It was carried
  forward by decision; the largest margin over the bar was another setting's
  (+0.030 at 256 / 1024, k 21, cosine, distance).
- **Uploads:** the 19 files not yet on the platform (2.56 GB).
  `--upload-jobs 3` keeps the uplink from saturating (see Stage 4b).
- **Time:** one trial; ours took 44 minutes.
- **Run it once.** A second launch is a second optimization, not a resume.
  `fit/test.py` takes the latest all-21 result on this deployment.
- **`fit/compare_bar.py`** reads the run's `validation_set` and compares it with
  the bar's all-21 score at the same window/step (0.7511 at 512 / 512).

**What you should see:** `validation 25 files / 77,823 windows`, the upload,
then one trial: `w=512 step=512 k=31 cosine uniform completed macro-F1 0.7562
fill 0.90 wash 0.95 spin 0.64 drain 0.53 windows 77,823`. `compare_bar.py`
adds an `all 21` row: `bar 0.7511 (spin 0.66)  margin +0.0051  spin -0.02`.

**Writes:** `fit/out/optimize_<optimization id>.json`, with `validation_set: all`.

### Stage 5: test once

```sh
python fit/test.py --background                          # Omega on the Evals API, detached; log fit/out/test.log
python fit/baseline_bar.py --window 512 --step 512 --test   # the bar on the same test windows, local
```

**What `fit/test.py` does** (platform only):
1. Promotes the Stage 4c trial (this deployment's latest Stage 4c result in
   `fit/out/`, or `--optimization opt_...`:
   512 / 512, k 31, cosine, uniform, trained on the 4 library files) to a
   blueprint under the platform's key, `larco-otr_<trial>`, or reuses it if it was
   already promoted. `--blueprint-key` chooses the key, which can take the admin role. It
   lands in the project (`LARCO OSM`) that Stage 4's optimizations searched.
2. Uploads the 23 test files (18 cycles, whole), 3 at a time.
3. Submits two evals together: all 23 files (the test number), and the files
   of `cold_cotton_40_2` alone, the one test cycle seen in exploration. The
   platform reports pooled confusion matrices only, so "without it" is the
   first minus the second.
4. Waits, then prints macro-F1 and F1 per state for all 18, without
   `cold_cotton_40_2`, and for it alone, plus the confusion matrix.

Every step's id is recorded in `fit/out/test_state.json`, so a rerun resumes
where it stopped instead of promoting or testing again. **This is the one-shot
test:** once its number is seen, the setting and setup are frozen.

**What `baseline_bar.py --test` does:** takes the bar's setting chosen on
validation for 512 / 512 (level, k 51, l2), never re-chosen. It scores it once
on the same test windows: pooled, without `cold_cotton_40_2`, per program
family (cotton / eco / other) and per cycle. Per-cycle and per-family numbers
exist for the bar only; the platform's report is pooled.

**What you should see:** the promotion, the upload (23 files, 2,994 MB), two
evals run side by side (the one-cycle eval in minutes, the main one in about
35–40), then:

```
  all 18 test cycles                           macro-F1 0.7537  fill 0.91  wash 0.95  spin 0.64  drain 0.51  windows 67,585
  without becken_BWM5381IX_cold_cotton_40_2    macro-F1 0.7481  fill 0.90  wash 0.95  spin 0.63  drain 0.50  windows 63,426
  becken_BWM5381IX_cold_cotton_40_2 alone      macro-F1 0.8584  fill 0.97  wash 0.98  spin 0.83  drain 0.65  windows 4,159
```

and the bar on the same windows: `all 18 test cycles macro-F1 0.7365 fill 0.89
wash 0.95 spin 0.66 drain 0.45`. Rerunning `fit/test.py` reuses the saved ids
and doesn't test again.

**Writes:** `fit/out/test.json` (the summary), `fit/out/test_<eval id>.json`
(each eval), `fit/out/bar_test_w512_s512.json`.

### Stage 6: deliver to becken-flt

```sh
python fit/deliver.py --only wm_becken-flt_BWM5381IX_warm_fast-15_0.csv   # optional check, one short cycle
python fit/deliver.py --background                       # all 106 cycles (122 files) in 5 runs of ≤ 25 files, detached; log fit/out/deliver.log
python fit/deliver.py --resume                           # if the poller died: collect without starting anything
```

**What it does:**
1. Uploads the 122 delivery files (all 106 becken-flt cycles, whole, no
   labels; about 15 GB), 3 at a time, cached.
2. Packages the Stage 5 blueprint (in `fit/out/test_state.json`; `larco-otr_<trial>`),
   unchanged: a package carries no values, so it runs at the trial's window and step with
   the columns Stage 4 pinned. Then deploys the package as `batch`.
3. Runs it over the files in sessions (`--files-per-run`, default 25): the 122
   files, which are the 106 cycles (some split into segments at recording
   gaps, Stage 1b), go out as 5 sessions of 25, 25, 25, 25 and 22 files. Through
   bundles, all five started at once and showed `running`, but the platform
   processed them one at a time: they finished 25–50 min apart, 2 h 50 min in all.
   The package, deployment and every session id are saved in
   `fit/out/delivery/runs.json` as soon as each exists, before the script waits on
   it. A rerun collects those sessions instead of starting new ones.
4. Downloads every run's output and writes one predictions CSV per delivery
   file. A run can report `completed` while its last output is still being
   written, so a run counts as completed only once every file's predictions
   reach that file's end: the log shows `platform: completed; outputs 24 of 25
   complete (… still being written)`, then `completed: all 25 outputs complete`.

A run's outputs don't name their inputs, so rows are matched to files by
their finish timestamp: becken-flt's cycles never overlap in time. The log's
last line counts files with predictions, windows, invalid windows, rows that
matched no file, and failed runs.

- **Why 25 files per run:** it's a batching choice, not something the delivery
  requires. `--files-per-run N` changes it.
  - **1 run of 122 files** has the least overhead, but one failure loses
    everything.
  - **122 runs of 1 file** limits a failure to one file, but every run pays
    the startup cost, about a minute in the one-cycle check.
  - **25 per run** sits between them: a failed run costs about 20% of the
    delivery.
  - A failed run is recorded in `runs.json` and the others are still
    collected. Restarting only the failed batch isn't automated yet.
- **Check first (optional):** `--only <cycle>` delivers just those cycles into
  `fit/out/delivery_check/`, never mixed with the real delivery. It's a cheap
  way to see the output format before the full run.
- **Time:** upload about 7–9 min (15 GB); runs about 2 min per full cotton cycle,
  2 h 50 min for all 122 files in our first run, 1 h 33 min in our second and
  1 h 14 min on Dev on 2026-10-17.
  It varies with the platform's load.

**Writes:** `fit/out/delivery/<file>.csv` (the platform's output rows:
`finish_timestamp`, `predicted_state`, `invalid`, …) and
`fit/out/delivery/runs.json`.

### Stage 7: score the delivery

```sh
python fit/baseline_bar.py --window 512 --step 512 --delivery   # the bar on the same windows, local
python fit/score_delivery.py                                    # Omega's delivery, local
```

**What `score_delivery.py` does:** pairs each prediction with the held-back
label (`data/roles/delivery_labels/`, row for row) at its window's last row,
the `last_record` rule used throughout. It leaves out and counts windows the
platform marked invalid, and any whose finish time matches no labelled row.
Scores are platform-style (macro-F1 over the four states), reported:
- pooled over all 106 cycles;
- without the two cycles listed on their own lines: `cold_cotton_40_2`, seen
  in exploration, and `cold_cotton_30_4`, with only 42% vibration coverage;
- for each of those two alone, per program family and per cycle.

It then prints the delivery number next to the bar on the same delivery
windows and Stage 5's test numbers: the same machine on new settings, against
a second, faulty unit of the same model.

**What `baseline_bar.py --delivery` does:** the same as `--test`, on
delivery. It scores the bar's validation-chosen setting (level k 51 l2),
never re-chosen, against the held-back labels.

**What you should see:** `all 106 cycles macro-F1 0.7008 fill 0.80 wash 0.94
spin 0.55 drain 0.51 windows 365,414`, 0 left out. For the bar: `all 106 delivery
cycles macro-F1 0.6927 fill 0.79 wash 0.93 spin 0.66 drain 0.38`.

**Writes:** `fit/out/delivery/scores.json`, `fit/out/bar_delivery_w512_s512.json`.

### Stage 8: serve it, one window per query

```sh
python fit/serve.py                          # the quickstart's 5 becken-flt cycles, every window (~25 min)
python fit/serve.py --files cold_cotton_0_0  # delivery files whose name contains these
python fit/serve.py --all --max-windows 20   # the first 20 windows of each of the 122 files
python fit/serve.py --windows-per-query 8    # up to 8 consecutive windows a query
```

Stage 6 delivers in batch: upload the files, run agents, download the outputs when
they're done. **Agent serving** keeps an agent loaded and answers a window in one
round trip, with no upload, queue or polling: what the machine's controller would
call every 2.56 s with the latest 512 readings. It runs on prod
(`https://platform.u1.archetypeai.app`), Dev (3 serving workers shared by everyone)
and Staging; the
[agent-serving example](https://github.com/archetypeai/agent-serving-example) has
the calls and their limits. Serve on the deployment Stages 4b–6 ran on
(`fit/out/` records the endpoint).

1. **Package:** of Stage 5's promoted blueprint itself. A package carries no values,
   so `data_columns` (the 9 channels) and `timestamp_column: "timestamp"` were pinned
   at Stage 4: the source takes them from the CSV header in batch, and a served query
   has none. The platform supplies the `atai-records` serving connectors in place of
   the CSV source and sink.
2. **Serving deployment and session:** the package deployed as `serving` (the agent
   placed on a worker and loaded, seconds), and a session opened on it, queried at
   `POST /api/agents/sessions/{id}/query`.
3. **Delivery files replayed a window at a time.** Every query carries one window,
   512 rows of the 9 channels, one list per channel, and gets one record back:

   ```json
   {"finish_timestamp": 511, "invalid": "false", "p_drain": 0, "p_fill": 0.6451613, "p_spin": 0,
    "p_wash": 0.3548387, "predicted_state": "fill", "start_timestamp": 0}
   ```

   A served agent keeps nothing between queries, so a query must hold the whole
   window. The timestamps are row indices within the query, not times. By default
   the 5 short cycles the quickstart delivers (3,178 windows), so the two examples'
   replays can be compared; `--all` replays all 122 files (365,414 windows, about
   two days at one window a query).
4. **Every answer against Stage 6:** `predicted_state` and the four probabilities
   (to within 10⁻⁴), and the macro-F1 against the held-back labels, served and
   batch.
5. **Cleanup:** the session cancelled, the deployment stopped, and the session,
   deployment and package deleted, however the replay ends (Ctrl-C, SIGTERM and
   SIGHUP included); each id goes to `fit/out/serve_state.json` before the script
   waits on it, and stays there until then.

**What you should see** (Dev, 2026-10-16):

```
served 3,178 windows of 5 file(s) in 3,178 queries, 1754 s
  against the delivery (batch): predicted_state identical in 3,176/3,178, probabilities within 1e-4 in 3,170/3,178 (max difference 3.2e-02); invalid 0
  latency per query: median 521 ms, p95 773 ms, max 2011 ms
  served  macro-F1 0.7966  fill 0.90  wash 0.87  spin 0.69  drain 0.73
  batch   macro-F1 0.7962  fill 0.90  wash 0.87  spin 0.69  drain 0.74
  -> fit/out/serving/serve_5files_wpq1.csv / .json
```

On Dev on 2026-10-17, the same run took 1,608 s (median 433 ms, max 22 s) and
matched in 3,171 windows instead of 3,170, with the same macro-F1s. On prod on
2026-10-30, after Stages 4c–7 there gave this README's numbers: 1,721 s (median
524 ms, p95 663 ms, max 1,573 ms), the state identical in 3,177/3,178 and the
probabilities in 3,171, and served and batch both at macro-F1 0.7966. With
`--windows-per-query 8`, the same day:

```
served 3,178 windows of 5 file(s) in 399 queries, 827 s
  against the delivery (batch): predicted_state identical in 3,176/3,178, probabilities within 1e-4 in 3,171/3,178 (max difference 3.2e-02); invalid 0
  latency per query: median 1856 ms, p95 3200 ms, max 4936 ms
  served  macro-F1 0.7966  fill 0.90  wash 0.87  spin 0.69  drain 0.73
  batch   macro-F1 0.7962  fill 0.90  wash 0.87  spin 0.69  drain 0.74
  -> fit/out/serving/serve_5files_wpq8.csv / .json
```

- **Served is batch, but for a neighbour now and then.** 3,170 of the 3,178 windows
  answer exactly as Stage 6, every probability included. Each of the other 8 differs
  by one vote of the 31 neighbours (a probability 1/31 = 0.032 off): one neighbour
  swapped, most likely by the tiny float difference between served and batch
  embeddings. 6 of them keep their state; 2 sat at a near-tie (12 votes against 12,
  and 13 against 12) and changed it, for a macro-F1 0.0004 higher. It's the same kind
  of difference as between two deployments (5 of 432,999 windows). The quickstart's
  k 5 model, served the same way, answered all 3,178 windows exactly as batch.
- **About 0.55 s a window** (0.4–0.6 s median on Dev and prod, depending on load), so the 5
  cycles take 25–35 minutes, about 4 times faster than the data, which arrives a
  window every 2.56 s. More windows a query cost less per window, but the query
  waits for them: `--windows-per-query 4` took 1.5 s a query (0.38 s a window), and
  8 took 1.9 s (0.26 s a window, half the time of one a query), with the same answers.
- **One `fit/serve.py` at a time.** Every run keeps its ids in
  `fit/out/serve_state.json`, so a second run at once overwrites the first's, and
  either's cleanup cancels the other's agent.
- `fit/serve.py` exits 1 only if more than 0.1% of the states differ.

**Writes:** `fit/out/serving/serve_5files_wpq1.csv` (a row per window) and `.json`
(the summary).

### Stage 9: watch it in a browser

```sh
python fit/library_embeddings.py     # once: the library's embeddings, for the app's embedding space
cd app-serving && npm install && npm run dev     # http://localhost:5182
```

Stage 8 in a browser: [`app-serving/`](app-serving/README.md) replays a becken-flt
cycle at 200 Hz, a 512-row window every 2.56 s, through a serving session of the
Stage 5 model, and shows the state it calls (the machine drawn filling, washing,
spinning or draining), the four probabilities, a timeline of the cycle, the
embedding space and a log of state changes. Any of the 122 delivery files can be
replayed.

- **`fit/library_embeddings.py`:** the model is a registry artifact, so the library
  it compares windows with can't be read back. A package can't turn
  `output_embeddings` on, so this first makes an embeddings blueprint from Stage
  5's document with `output_embeddings: true`: the same kNN, in seconds (on the free
  trial, which can't create blueprints, a 1-trial optimization at Stage 5's point,
  promoted). Then it runs
  the 4 library files through it in batch sessions and writes
  their 3,200 windows, on the 2 directions that best separate the four states, to
  `app-serving/static/library-view.{json,bin}`.
  Ids go to `fit/out/library_state.json`. The repo ships the view (from this
  README's model), so run it again only after promoting another model.
- **The app** holds a serving worker while it runs: its bridge packages the
  embeddings blueprint, deploys it as serving and opens a session. It deletes the
  session, deployment and package when it stops (Ctrl-C or `npm run stop`); the ids
  sit in `fit/out/app_serving_state.json` until then.

Needs Node 20+ and mosquitto (`brew install mosquitto`). The app's README has the
architecture, the settings and the ports.

### Cleanup

```sh
python fit/cleanup.py            # what would be deleted, and what stays
python fit/cleanup.py --yes      # delete it
```

It deletes, from the packages recorded in `fit/out/`, Stage 6's delivery (the outputs
are already in `fit/out/delivery/`), Stage 8's serving replay if `fit/serve.py` was
killed before it could (`kill -9`, a closed laptop), and Stage 9's: the app's serving
deployment if its bridge was killed the same way, and the library-embedding sessions.
For each package the platform's own listings (`GET /api/agents/deployments?package_id=`,
then `GET /api/agents/sessions?deployment_id=`) give its deployments and their
sessions, so ones a rerun replaced are found too. Sessions go first, then
deployments, then the package: each holds the next. A serving deployment holds a
serving worker until it is stopped. One object that won't delete doesn't stop the
rest: they're listed at the end. **What stays:** the project and its copy of `osm`,
the promoted blueprints (Stage 5's and the embeddings one; deleting one needs the
admin role), and the optimizations and evals. After a cleanup, `fit/deliver.py
--resume` can't collect again.

To see which serving deployments are up:

```sh
set -a; source .env; set +a
curl -s "${ATAI_API_ENDPOINT%/api}/api/agents/deployments?status=ready&limit=100" -H "Authorization: Bearer $ATAI_API_KEY" \
  | jq -c '.data[] | select(.kind=="serving") | {id, package_id, project_id, created_at}'
```

### If a result differs

- **A FAIL you have looked at and want to keep for now** goes in
  `prep/acknowledged.py`, with the reason. It is then still printed, but it
  no longer blocks the next stage.
- **On another deployment,** expect the same numbers to the fourth decimal,
  with a handful of windows predicted differently (5 of 432,999 in our second run,
  4 of 365,414 delivery windows on Dev on 2026-10-17), and a different Stage 4b draw.
  Dev's draw on 2026-10-17 picked the same setting (0.7547); it also drew
  256 / 1024, k 31, l1, uniform at 0.7559, whose margin over the bar (+0.032) is
  larger than the chosen setting's (+0.014).
- **Anything else that differs** from the expected results above means the
  inputs changed. Check `data/raw/` against `data/manifest.json`; Stage 1a's
  `files` check does exactly that.

## Licence

The code is under the [Apache License 2.0](LICENSE). The LARCO data, and the files
derived from it in `data/`, stay under the dataset's own licence: see
[Data attribution](#data-attribution).

## Data attribution

All washing-machine data used here comes from the **LARCO** dataset, "Household
**La**undry Appliance **R**esource **C**onsumption and **O**peration Dataset":

- **Authors:** Žygimantas Jasiūnas, João Alexandre Braz Ferreira, Tiago
  Julião, José Cecílio, Guilherme Carrilho da Graça, Pedro M. Ferreira.
- **Dataset:** Zenodo, 2026, [doi:10.5281/zenodo.19666168](https://doi.org/10.5281/zenodo.19666168).
- **Paper:** *Scientific Data*, 2026, [doi:10.1038/s41597-026-07361-6](https://doi.org/10.1038/s41597-026-07361-6).
- **Licence:** `general.zip`, `vibrations.zip` and `audio.zip` are under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/);
  the dataset's scripts are MIT, and its weather data ODbL 1.0. The dataset's
  `LICENCE.txt` is in `data/`, next to the downloaded files.
- **No endorsement.** The authors are not involved in this example and do not
  endorse it.

**What was changed** (as CC BY 4.0 requires):
- **selection:** the 199 cycles of the two Becken BWM5381IX units that have
  vibration; the 9 accelerometer channels only;
- **resampling:** every cycle resampled to an exact 200 Hz grid (cubic spline),
  with samples beyond ±2.2 g removed and cycles split at recording gaps;
- **labels:** derived per second from the dataset's measurements: fill / wash
  / spin / drain, with heating folded into its drum or water state;
- **scaling:** every channel z-scored with the library cycles' statistics;
- **layout:** assigned to roles (library, validation, test, delivery), the
  library cut into one file per state, and the delivery labels held back in
  separate files.

The packed role files in `data/archives/` are these derived files. Three of the
dataset's own files are included unchanged: `data/LICENCE.txt`,
`data/aggregated_data.csv` and `data/metadata.xlsx` (from `general.zip`).

The code is under its own licence: see [Licence](#licence).

## Platform behaviour worth knowing

Found while building this example, and reproducing it on a second deployment:

- **More than ~1,500 training files in one optimization never runs.** The
  platform stores the whole config in one object of at most 1 MiB. Over
  that, the job is retried forever while the API shows `running` / `pending`,
  with no error. Hence this example's library is a few files, one per state.
- **Training files may contain time gaps, but windows across a gap are
  silently dropped.** A library file made of separate stretches, with forward
  jumps between them, trains fine. Any window that crosses a jump fails the
  sampling-rate check and is skipped without being counted, so the model
  trains only on windows within a stretch. This example puts every jump on a
  whole-window boundary, and its bar cuts windows the same way.
- **Scored files may not contain gaps, unless every jump falls on a window
  boundary.** In a validation or test file, a single window across a jump
  fails the whole trial or eval: "eval-mode test data must not contain
  windows a validation node rejected". This is deliberate (ground truth is
  only scored on data expected to be valid). So validation, test and delivery
  files are one continuous file per recording segment.
- **`sample_rate_interval_tolerance` is relative to the window's mean
  interval.** The default is 0.05. One jump inside a 1,024-row window
  deviates by ~1,000×, so loosening to 10 (as tried) doesn't pass it; it
  would take roughly the window size. The search space can't set it to
  `null` or "warn", so the check can't be switched off per run.
- **Timestamps may be fractional epoch seconds, epoch milliseconds or ISO
  8601,** all read to the millisecond at 200 Hz.
- **Macro-F1 counts a state the model knows but the scored data lacks as
  F1 = 0.** Every scored set must contain every state.
- **A run can report `completed` before its last output file is fully
  written.** Under bundles, in our second run, all 5 delivery runs did: each one's last file was
  still short at `completed`, and complete about a minute later.
  `deliver.py` counts a run as completed only once every file's predictions
  reach that file's end. On Dev on 2026-10-17, two runs went further: they reported
  `completed` with no error after 3.5 and 12 min, with outputs for only 1.4 and 4.8
  of their 25 files, which never grew (`agt_3jyyxs6mbg9sx9te384g3tph66` /
  `job_3m57dtapr4957vdbwa2t16bre0`, `agt_3j6zwkjj4z8rx8p5xbb9rs7twb` /
  `job_1t185avc508mfr7xb6arbt62a8`). `deliver.py` warns after 10 minutes of waiting;
  moving `fit/out/delivery/` aside and running again delivered all 5 runs in full.
- **Results reproduce across deployments, to a few windows in 100,000.** The
  same setting on two deployments gave the same scores to the fourth
  decimal at every stage, and the same window counts; 5 of 432,999 test and
  delivery predictions differed. A random search (`--max-trials` below the
  space) draws different settings on each run, though.
- **Served answers are batch's** (agent serving, Dev, 2026-10-16): on the 3,178 windows of 5 cycles,
  every state and probability matched Stage 6's but 8 windows a neighbour's vote off
  (k 31; 2 of them changed state at a near-tie), and the quickstart's k 5 model matched
  on all 3,178. A rerun on 2026-10-17 matched in 3,171, at 1 and at 8 windows a query,
  and prod on 2026-10-30 in 3,171 (the state in 3,177).
  A served agent keeps nothing between queries, so each query carries the whole
  512-row window, and it numbers the rows itself (0–511). An agent left without a
  query for 20 minutes is released, and a query to it then answers 409.
- **Delete in order:** a deployment that still has sessions, or a package that still
  has deployments, can't be deleted. Sessions first, then the deployment (stopped),
  then the package. `GET /api/agents/deployments?package_id=` and
  `GET /api/agents/sessions?deployment_id=` list what a rerun replaced.

## Repo layout

| path | what it is |
|---|---|
| `prep/larco.py` | where LARCO's files are on Zenodo, and reading single members of its remote zips |
| `prep/split.py` | Stage 0a: the setting-group split → `data/split.json` |
| `prep/download.py` | Stage 0b: label and vibration files → `data/raw/`, plus `data/manifest.json` |
| `prep/preflight_raw.py` | Stage 1a: raw-cycle preflight → `data/preflight_raw.json` |
| `prep/states.py` | the four states and the per-second priority rule, shared by every stage |
| `prep/prepare.py` | Stage 1b: 200 Hz grid + state per row → `data/prepared/<cycle>.parquet`, `data/prepare_report.json` |
| `prep/preflight_prepared.py` | Stage 1c: prepared-file preflight, including a resampling tone test → `data/preflight_prepared.json` |
| `prep/preflight_common.py`, `prep/acknowledged.py` | the shared PASS / WARN / FAIL report, and the FAILs kept on purpose |
| `prep/build_roles.py` | Stage 2: role files → `data/roles/` (library, validation, test, delivery, delivery_labels, `zscore_stats.json`, `manifest.json`) |
| `prep/preflight_roles.py` | Stage 3: role-file preflight against the platform's rules → `data/preflight_roles.json` |
| `fit/atai.py` | platform helpers, on the official python client: the project, packages, deployments and sessions, uploads, polling |
| `fit/probe_timestamps.py` | the 200 Hz timestamp-format probe on the Optimize API → `fit/out/probe_timestamps_<blueprint>.json` |
| `fit/baseline_bar.py` | Stage 4a: level / FFT kNN baselines, per window/step → `fit/out/bar_validation_w<W>_s<S>.json`; with `--test` / `--delivery`, the chosen bar on Stage 5's / Stage 7's windows |
| `fit/optimize.py` | Stages 4b and 4c: uploads (cached), optimizations on the Optimize API: random search over `--pool full` on the 6 search cycles, or one setting on all 21 (`--validation all`); platform only → `fit/out/optimize_<id>.json` |
| `fit/compare_bar.py` | optional: each trial against the bar on the same window/step and cycles, with its margin → `fit/out/compare_bar.json` |
| `fit/diagnose_wash_heating.py` | the five-state diagnostic behind folding heating into wash → `fit/out/five_states/diagnose_wash_heating.json` |
| `fit/probe_gaps.py` | the time-jump probe behind the one-file-per-state library → `fit/out/probe_gaps_<blueprint>.json` |
| `prep/background.py` | `--background` for long runs: nohup + caffeinate, output to a log |
| `prep/archive_roles.py` | pack `data/roles/` into Git LFS tar.xz parts under `data/archives/`, or unpack them (skip Stages 0–3) |
| `data/archives/` | the packed role files (Git LFS) and their `SHA256SUMS` |
| `fit/test.py` | Stage 5: promote the Stage 4c trial, test once with the Evals API → `fit/out/test.json` |
| `fit/deliver.py` | Stage 6: package of the Stage 5 blueprint → batch deployment → sessions over becken-flt → `fit/out/delivery/<file>.csv` |
| `fit/score_delivery.py` | Stage 7: the delivered predictions against the held-back labels → `fit/out/delivery/scores.json` |
| `fit/serve.py` | Stage 8: a serving deployment of the Stage 5 blueprint and a session, a window per query, against Stage 6 → `fit/out/serving/` |
| `fit/library_embeddings.py` | Stage 9, once: an embeddings blueprint, the library through it in batch, PCA 50 → LDA 2 → `app-serving/static/library-view.{json,bin}` |
| `app-serving/` | Stage 9: the browser app, with a serving bridge and a replayer ([its README](app-serving/README.md)) |
| `fit/cleanup.py` | delete the sessions, deployments and packages of Stages 6, 8 and 9, from `fit/out/` |
| `MIGRATION.md` | the move from bundles and instances to projects, packages, deployments and sessions |
| `data/` | the listing, split, licence, metadata and downloaded cycles (`data/raw/` gitignored) |
