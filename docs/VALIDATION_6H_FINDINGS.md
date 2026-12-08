# What happened in the six-hour runs

The final records list six runs at about six hours, all with status 0. Full
mode used Mux source fragments. LSP2D used the paper's two-dimensional
baseline. The campaign logs are omitted. The retained stats have a time series
for full seeds 0 and 1 and a corrected final row for full seed 2.

| mode | seed | status | runtime | corpus | solutions | executions | edges | parse timeouts | replay | source |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| full | 0 | 0 | 6:00:09 | 3,229 | 0 | 2,117,663 | 64,841 | 305 | none needed | run.json, stats |
| full | 1 | 0 | 6:00:07 | 3,219 | 0 | 2,184,134 | 64,053 | 43 | none needed | run.json, stats |
| full | 2 | 0 | 6:00:04 | 3,226 | 0 | 2,160,962 | 64,405 | 32 | none needed | corrected final row |
| baseline | 0 | 0 | 6:00:11 | 1,131 | 4 | 4,458,668 | 24,260 | 0 | 4/4 crash | run.json, stats, summary.md |
| baseline | 1 | 0 | 6:00:09 | 1,202 | 2 | 4,791,897 | 24,682 | 0 | 2/2 crash | run.json, stats, summary.md |
| baseline | 2 | 0 | 6:00:04 | 1,287 | 4 | 4,598,102 | 24,559 | 0 | 4/4 crash | corrected final row and replay report |

The seed 2 final rows use the corrected run totals. The historical full-mode
log ends at about 3 h 26 min, so it cannot independently verify the corrected
six-hour totals. The baseline replay reports independently account for all
ten saved crash inputs.

## Throughput and parse timeouts

Full mode ran at 98.0, 101.1, and 100.0 executions/s. LSP2D ran at 206.3,
221.8, and 212.8 executions/s. These rates divide the final execution count
by each run's elapsed seconds. Full mode hit the 500 ms parse deadline
305, 43, and 32 times. LSP2D logged zero parse timeouts in all three runs.

## Size limits in the retained runs

A prior check of four six-hour logs found no output capture warnings. The
check did not cover either seed 2 run. The largest retained corpus file was 1,018,784
bytes (about 0.97 MiB). Saved file size can differ from the size of an input
in shared memory. We did not record per-execution input sizes, map-limit hits,
or how often the fuzzer discarded an incremental parse tree and started fresh.

## Reproducible crashes

LSP2D saved ten crash inputs across three seeds. All ten crashed when replayed against the ordinary, uninstrumented Mux LSP binary. Each replay ended with SIGABRT and `fatal runtime error: stack overflow, aborting`.

Nine of the ten crash with only the first four messages of the exported transcript. In those nine cases, the fourth message is a second `textDocument/didOpen`, usually carrying roughly 1 KB to 2 KB of repeated punctuation. Its languageId varies across `typescript`, `python`, `cpp`, and `javascript`. One case needs later messages to crash. The ten replays ended in the same kind of failure. We have not confirmed the exact code responsible. Full mode found no solutions, so none of these came from context-aware fuzzing.

## Compiler follow-up after the experiment

The ten failures found in the campaign were fixed in the Mux repos after the
measurements. The frontend patch replaces deep-recursion sites with iterative
walks:

- Prefix `!` and `-` parsing collects operators, parses the operand once, and
  rebuilds the chain (`parser/expressions.rs`). Semantic analysis collects the
  same chain, analyzes the inner node once, and validates operators outward
  using operand types and editor references (`semantics/expressions.rs`).
- Type resolution folds prefix operators from the operand outward and stops at
  `!`, whose result is `Bool` (`semantics/mod.rs`).
- Expression and statement `Drop` implementations drain children through a
  `WorkList`. Unary operands can be taken before drop. The walk includes
  lambdas, match arms, blocks, and where clauses (`ast/nodes/cleanup.rs`).
- Syntax tree drop, node searches, test collection, and expression-chain
  lowering use explicit stacks. Lowering preserves span and evaluation order
  across unary, field, index, and call nodes (`syntax/mod.rs`).
- MuxDoc declaration collection and node search use pending stacks
  (`muxdoc.rs`). Warning collection uses an explicit work stack across
  expression and statement blocks, preserving warning order and spans
  (`semantics/warnings.rs`).
- Call sites in constant folding, declarations, definite assignment, and
  where clauses handle the new unary operand type separately from field
  access.

Tests were added for deep prefix chains, drop-once ownership, warning order
and spans, and editor-reference parity. Earlier bounded tests reported 215
compiler library tests, 13 AST tests, frontend location parity, and workspace
Clippy with warnings denied. Those counts predate the full patch described
here and are not its complete validation result.

The ten replay reports describe the original build and remain the historical
campaign result. The remaining gap is separate: `analyze_unary_expr` in
`semantics/expressions.rs` still recurses on postfix unary nodes and can
overflow in debug builds.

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
