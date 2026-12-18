# Reproducing the observer memory studies

[Checkpoint overview](README.md) · [Findings](FINDINGS.md) · [Attribution](CREDITS.md) · [Original file checksums](SHA256SUMS.txt)

## Choose the evidence

The documents identify a separate archive set by filename and SHA-256. The study files are not bundled with this documentation. Use an original Kit or Records archive for each study you want to run. A checkout of the reference engine alone lacks the experimental programs and trained parameters. No public download location is assumed here.

- **Kit** includes source, fitted inputs, specifications, summaries, integrity checks and replay scripts. Start here to reproduce the numerical findings.
- **Records** adds the saved data arrays for direct comparisons. Each contains the corresponding Kit payload plus additional files and its own manifest. Some long input streams regenerate from their seeds.
- **PDF** gives a readable summary. The numerical scripts do not regenerate typeset PDF bytes.

The filenames take the form `QOFT-<study>-Kit.zip`, `QOFT-<study>-Records.zip` and `QOFT-<study>.pdf`, using the exact study names below. Keep each extraction separate. Leave the original archives untouched.

## Checkpoint verification

All 24 originals matched the [checksum list](SHA256SUMS.txt). Across 16 archives all 1,410 file entries covered by top-level manifests verified. This includes repeated inherited files and excludes the top-level manifests themselves. All 666 shared entries matched across Kit and Records pairs. Records adds 78 entries in total. These checks establish agreement with local files. They provide no independent timestamp or third-party replication.

**All eight Kit replays completed successfully** in separate extractions for this checkpoint. Replay used the supplied model parameters, with the continuation and crossed follow-ups enabled for studies 6 and 7. The scripts also compile the numerical helpers they need and perform their own checks. The two optional Records audits listed below also reproduced their archived JSON outputs byte for byte. This review did not repeat full refits or every Records array comparison. Original fit and replay logs remain in their respective archives. A matching replay can reproduce a failed scientific criterion.

| Study | Kit entries | Records entries | Root protocol and local lock | Outcome to check |
|---|---:|---:|---|---|
| 1 · Lasting-Influence | 34 | 44 | `PROTOCOL.md`, `lock.json` | `results.json`, `swaps.json` |
| 2 · Memory-Confidence | 40 | 55 | `PROTOCOL.md`, `lock.json` | `outcomes.json`, `speed.csv` |
| 3 · Confidence-Reliability | 52 | 60 | `PROTOCOL.md`, `lock.json` | `results.json`, `matched.json` |
| 4 · Confidence-Fusion | 68 | 76 | `FUSION.md`, `fusion-lock.json` | `results.json`, `slow-results.json` |
| 5 · Learned-Confidence | 72 | 79 | `LEARNED.md`, `one-lock.json` | `one-results.json`, `order.csv` |
| 6 · Clockless-Time | 105 | 115 | `TIME.md`, `time-lock.json` | `results.json`, `continuous.csv` |
| 7 · Boundary-Memory | 128 | 142 | `BOUNDARY.md`, `lock-boundary.json` | `findings.json`, `crossed.csv` |
| 8 · Ambiguous-Context | 167 | 173 | `AMBIGUITY.md`, `locked.json` | `results.json`, `adaptation.csv` |

## Environment

The review used Linux, Python 3.12.16, g++ 14.2.0 with C++17 and OpenMP, and Node.js 24.24.0. Node runs the TypeScript comparisons in studies 1–5. On Windows, use a Linux environment such as WSL. The pinned packages are NumPy 2.3.5, pandas 2.2.3, SciPy 1.17.0 and scikit-learn 1.8.0. The review environment also had threadpoolctl 3.6.0. Scientific-library or compiler differences can affect strict numerical comparisons.

Use a writable working directory with a writable parent and adequate temporary storage. Keep Python assertions enabled. The simulations run offline after dependencies are installed. Never combine the contents of different archives.

## Worked example for Ambiguous Context

Place the original Kit and a copy of this document’s `SHA256SUMS.txt` in an empty working directory. Use Bash with GNU coreutils, Python 3.12, venv, unzip and g++ available. Pick an unused extraction path.

~~~bash
set -e
unset PYTHONOPTIMIZE
grep -F '  QOFT-Ambiguous-Context-Kit.zip' SHA256SUMS.txt | sha256sum -c -
mkdir ambiguous-replay
unzip -q QOFT-Ambiguous-Context-Kit.zip -d ambiguous-replay
python3.12 -m venv observer-env
source observer-env/bin/activate
cd ambiguous-replay
sha256sum -c MANIFEST.sha256
python -m pip install -r source/base/requirements.txt
python reproduce.py
~~~

The successful run ends with `All results, packed observer checks and available arrays reproduced.` The saved `results.json` still has `all_pass` set to false. That is the expected outcome for the combined performance target. To verify all 24 original files together, run `sha256sum -c SHA256SUMS.txt` in a directory containing all of them.

## Commands for each archive

For a different study, substitute its filename and choose a fresh directory. Verify the internal manifest at its extraction root. Install dependencies with `python -m pip install -r` followed by the path below. Run only the command for that study.

| Studies | Requirements path | Replay using existing fits | Refit designated components and replay |
|---|---|---|---|
| 1–5 | `requirements.txt` | `python reproduce.py` | `python reproduce.py --refit` |
| 6 | `base/requirements.txt` | `python reproduce_time.py --ongoing` | `python reproduce_time.py --refit --ongoing` |
| 7 | `base/requirements.txt` | `python reproduce.py --followup` | `python reproduce.py --refit --followup` |
| 8 | `source/base/requirements.txt` | `python reproduce.py` | `python reproduce.py --refit` |

A refit covers only the components the study trains. Earlier fitted observers can remain fixed. The last three kits embed material from prior studies. Run the script at the extraction root. Omit `--ongoing` or `--followup` only when deliberately skipping that separate analysis.

- To retain newly generated records, use `--save-raw` for studies 1–5 or `--keep` for 6–8. Choose a fresh location because the scripts create output directories.
- Two additional audits are available from fresh **Records** extractions. Study 3 uses `python check_matched.py`. Study 5 uses `OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1 OMP_NUM_THREADS=1 python extra_checks.py`. They write JSON files, so use disposable copies after verifying the originals.
- For study 5, follow the [precision comparison](STATE-PRECISION.md) for individual decision changes. For study 8, read `summary.csv` by window, arm and gap. Use `first` for the ambiguous query and `last` for readings 9–16. The offline ranking comparison in `diagnostic.csv` is exploratory.

## Check the study 7 interval note

In `duration.csv`, use the 48 rows and six fields `accuracy`, `repeat`, `novel`, `later`, `compression` and `boundary_gain`. The stored normal interval half-width uses `NormalDist().inv_cdf(1 - 0.025 / 256)`. For a retrospective sensitivity check multiply each half-width by the ratio of the same quantile computed with 288 to the one computed with 256. Hold the center fixed. Compare both bounds with 0.5 for the first four fields and zero for the last two. All 288 interval classifications remained unchanged. This calculation leaves the original protocol intact.

If a comparison fails, record the failing command, environment, archive hash and first mismatched output. Check the initial checksum and original compiler and package versions before interpreting a numerical difference. Do not replace the expected scores with the new output.
