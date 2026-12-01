# Six-hour validation findings

All six runs completed with status 0 and roughly six hours of runtime. Full mode used mined Mux grammar fragments. Baseline used the paper's two-dimensional mode. Seeds 0 and 1 have their local logs and stats. Seed 2 ran elsewhere, so those local logs were removed and the reported values come from `run.json` and the retained summary.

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

Full mode hit the 500 ms parse budget 305, 43, and 15 times across the three seeds. No full run produced a solution or an OOM. Baseline mode hit no parse timeouts. The timeout turns a runaway parse into a skipped mutation, which is why the full runs survived. The underlying tree-sitter problem and the fixes are in `LSPFUZZ_PARSE_OOM_FINDINGS.md` and `MUX_TREE_SITTER_FIX_FINDINGS.md`.

## Reproducible crashes

Baseline mode found ten unique solutions across the three seeds. All ten crashed when replayed against the ordinary, uninstrumented Mux LSP binary. Every crash was SIGABRT with `fatal runtime error: stack overflow, aborting`.

Nine of the ten crash with only the first four messages of the exported transcript. The fourth message is a second `textDocument/didOpen` carrying roughly 1 KB to 2 KB of repeated `!` or `-`, with languageId `cpp` or `javascript`. One case needs later messages to crash. This is one shared failure mode in Mux LSP, not ten distinct bugs. Full mode found no solutions, so none of these came from context-aware fuzzing.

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
