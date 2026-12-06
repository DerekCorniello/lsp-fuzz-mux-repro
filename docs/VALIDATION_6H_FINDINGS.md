# What happened in the six-hour runs

All six runs finished with status 0 after about six hours. Full mode used fragments from Mux source. The baseline used the paper's two-dimensional mode. I kept the logs and stats for seeds 0 and 1. For seed 2, I used `run.json` and the saved summary because the run happened elsewhere and the local logs were removed.

| mode | seed | status | runtime | corpus | solutions | executions | edges | parse timeouts | replay | source |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| full | 0 | 0 | 6:00:09 | 3,229 | 0 | 2,117,663 | 64,841 | 305 | none needed | run.json, stats, fuzzer.log |
| full | 1 | 0 | 6:00:07 | 3,219 | 0 | 2,184,134 | 64,053 | 43 | none needed | run.json, stats, fuzzer.log |
| full | 2 | 0 | 6:00:35 | 8,070 | 0 | 2,160,000 | 174,405 | 15 | none needed | run.json, final stats line |
| baseline | 0 | 0 | 6:00:11 | 1,131 | 4 | 4,458,668 | 24,260 | 0 | 4/4 crash | run.json, stats, summary.md |
| baseline | 1 | 0 | 6:00:09 | 1,202 | 2 | 4,791,897 | 24,682 | 0 | 2/2 crash | run.json, stats, summary.md |
| baseline | 2 | 0 | 6:00:35 | 1,287 | 4 | 3,680,748 | 24,559 | not recorded | 4/4 crash | run.json, summary.md |

Seed 2 parse timeouts come from the capture snapshot taken before those local logs were removed. Baseline seed 2 has no final stats line, so its numbers come from `summary.md`.

## Parse timeouts

Full mode hit the 500 ms parse budget 305, 43, and 15 times across the three seeds. No full run produced a solution or an OOM. Baseline logged zero parse timeouts for seeds 0 and 1. Seed 2 was not recorded. When a parse reached the deadline, the fuzzer skipped the mutation and continued. The underlying tree-sitter problem and the fixes are in `LSPFUZZ_PARSE_OOM_FINDINGS.md` and `MUX_TREE_SITTER_FIX_FINDINGS.md`.

## Size limits in the retained runs

The four retained six-hour logs contain zero output capture warnings. The two
seed 2 logs are unavailable. The largest retained corpus file was 1,018,784
bytes (about 0.97 MiB). Saved file size can differ from the size of an input
in shared memory. We did not record per-execution input sizes, map-limit hits,
or how often the fuzzer discarded an incremental parse tree and started fresh.

## Reproducible crashes

LSP2D saved ten crash inputs across three seeds. All ten crashed when replayed against the ordinary, uninstrumented Mux LSP binary. Each replay ended with SIGABRT and `fatal runtime error: stack overflow, aborting`.

Nine of the ten crash with only the first four messages of the exported transcript. In those nine cases, the fourth message is a second `textDocument/didOpen`, usually carrying roughly 1 KB to 2 KB of repeated punctuation. Its languageId varies across `typescript`, `python`, `cpp`, and `javascript`. One case needs later messages to crash. The ten replays ended in the same kind of failure. We have not confirmed the exact code responsible. Full mode found no solutions, so none of these came from context-aware fuzzing.

## Reproducing the crashes

The raw solutions, exported transcripts, and replay reports for all three baseline runs are in `repro/baseline-crashes/`. To regenerate and replay a case:

```sh
upstream-lsp-fuzz/target/release/lsp-fuzz-cli export-baseline \
  --solution-dir repro/baseline-crashes/rep3/solutions \
  --output-dir /tmp/baseline-rep3-exported --language Mux
python3 targets/mux/replay.py \
  --input /tmp/baseline-rep3-exported \
  --executable build/mux-normal-target/release/mux --arg lsp --jobs 4
```

`replay.py` exits 1 when crashes are found, which is the expected result here. The saved reports are `repro/baseline-crashes/replay-rep1.json`, `replay-rep2.json`, and `replay-rep3.json`.

## Runtime and memory

The paper ran each setup ten times for 24 hours per run. Across the full
study, that added up to 200 CPU-days on a machine with 1 TB of RAM. The paper
gives the machine’s RAM but does not specify a per-process cap. I ran six
campaigns for six hours each, for 36 run-hours total. A longer run might have
given full LSPFuzz more chances to hit the stack overflow. We did not test
whether more time would have changed the outcome.
[Paper, Section V-B](https://scholar.henryhc.net/files/publications/2025/ASE2025-LSPFuzz.pdf#page=7).
