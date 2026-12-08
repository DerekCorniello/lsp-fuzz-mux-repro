# Results layout

The [results CSV](../docs/report-data.csv) has the final counts. The
[six-hour findings](../docs/VALIDATION_6H_FINDINGS.md) explain the results.

Git tracks metadata and stats from the three full six-hour
runs. Look in `validation-parse-timeout-6h` and its
`-rep2` and `-rep3` variants. The raw baseline runs stay local. The final six-hour campaign logs are omitted. This repository has the baseline [replay records](../repro/baseline-crashes/) and final counts.

`local-archive/` holds the earlier pilots, memory diagnostics, and short
validation runs from this checkout. The older investigation notes may refer
to these folders by their previous paths under `results/`. If a path is
missing, look under `results/local-archive/` with the same folder name.
These scratch folders are ignored by Git.

New smoke tests and campaigns put their output here by default:

```text
results/
  smoke/
    protocol-<timestamp>.json      direct LSP smoke report
    coverage-<timestamp>.json      afl-showmap initialization-vs-requests delta
    <mode>-<timestamp>/
      fuzzer.log
      state/stats                  corpus,solutions,time,executions,edges
      state/corpus/
      state/solutions/
      exported/<case>/workspace/
      exported/<case>/requests/message_*
      replay.json
      smoke-summary.json
  full/
    rep-1/ ... rep-3/
      fuzzer.log
      run.json
      state/stats
      state/corpus/
      state/solutions/
      exported/
      replay.json
  baseline/
    rep-1/ ... rep-3/
      exported/<case>/workspace/main.mux
      exported/<case>/transcript.lsp
  no-context-awareness/
    rep-1/ ... rep-3/
  summary.json
  summary.md
  coverage-over-time.csv
```

`summary.md` contains the tables intended for the report. `summary.json` is the
machine-readable source. `coverage-over-time.csv` has one row per fuzzing cycle.
