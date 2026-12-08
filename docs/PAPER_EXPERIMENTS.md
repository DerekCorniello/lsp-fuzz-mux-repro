# What I ran from the LSPFuzz paper

Paper: Hengcheng Zhu et al., "LSPFuzz: Hunting Bugs in Language Servers",
ASE 2025, pp. 2209-2221. Replication subject: `mux lsp` at Mux compiler
`e0f4d43bd6e51bb48d428bf8ca174415294d08e9`.

| Paper item | Reproduction mechanism | Status |
|---|---|---|
| Context-aware LSP fuzzing | `scripts/20_run_campaign.sh full` using `Mux` grammar and mined fragments | completed, three six-hour runs |
| Two-dimensional baseline | `scripts/20_run_campaign.sh baseline` (`baseline-2d --language Mux`) | completed, three six-hour runs |
| No-context-awareness ablation | `scripts/20_run_campaign.sh no-context-awareness` | implemented, not run |
| Mux source-fragment corpus | `scripts/03_collect_fragments.sh` over compiler tests and examples | completed |
| Final edge coverage | final `state/stats` rows, summarized in `docs/report-data.csv` | completed for six runs |
| Edge coverage over time | `state/stats` time series | local series retained for seeds 0 and 1; seed 2 final values only |
| Executions per second | executions divided by elapsed seconds | completed for six runs |
| Unique solution inputs | LSPFuzz solution corpus per run | completed: 0 full, 10 baseline |
| Time to first failure | `time` field in solution file names | completed for baseline; no full solution |
| Operation-triggered vs code-loading failures | exported transcript and replay inspection | partial: apparent code-loading failure mode; no stack-based causal classification |
| Minimized inputs | exported LSP input (message sequence plus workspace); byte-level minimization is not part of the pinned snapshot | partial |
| Replay against ordinary build | `scripts/21_export_replay.sh` and `targets/mux/replay.py`; `export-baseline` decodes two-dimensional solutions into LSP transcripts | completed: 10/10 baseline inputs crash |
| Compiler follow-up | Iterative frontend walks in the Mux repos after the campaigns | ten failures fixed; separate debug-only postfix overflow remains |
| ASAN crash-stack deduplication | not used; Mux is built without ASAN and LSPFuzz runs with `--no-asan` | omitted |
| Original four subject servers | not applicable to a single-language replication | omitted |
| OSS-Fuzz deployment and maintainer-response measurements | out of scope | omitted |
| Multi-machine scaling | out of scope | omitted |

## Measurement controls

- Same machine for all configurations.
- Same Mux compiler, runtime, grammar, and AFL++ revisions in every run.
- Same seed per repetition across full and baseline:
  `seed = CAMPAIGN_SEED + repetition - 1`.
- Same execution timeout (`CAMPAIGN_EXEC_TIMEOUT_MS`), seed count, and power
  schedule defaults.
- Six-hour budget per repetition and three repetitions per configuration.
- LLVM 22.1.8, stable Rust 1.93.1 for Mux, nightly Rust for LSPFuzz.

## Failure classification

The replay tool records the last message delivered before the server exited.
The summarizer maps that method to a class:

- `code-loading`: `textDocument/didOpen`, `didChange`, `didClose`, or a
  `workspace/*` notification.
- `operation-triggered`: any `textDocument/*` request.
- `unknown`: no exported message or no method.

I called a failure reproducible if the exported case also crashed the ordinary
Mux build. Cases that did not crash again remain in the counts.

## Known limitations

- The pinned Mux server is written in Rust and built without ASAN, so
  LSPFuzz's ASAN stack-hash objective is disabled. I counted saved crash inputs and checked whether each still crashed on replay.
  The count does not tell us how many different bugs they hit.
- LSPFuzz's `reproduce` subcommand expects ASAN logs; this repository therefore
  uses the exported-message replay path for ordinary builds. The vendored CLI
  gains an `export-baseline` command that turns `TwoDimBaselineInput` values into
  `workspace/` plus `transcript.lsp` for the same replay tool.
- Byte-level test-case minimization is not implemented in the pinned LSPFuzz
  snapshot. Exported cases are message-level reproductions.
- Target stdout capture is capped at 1 MiB per execution. A server response
  that exceeds the cap is truncated and logs a warning, so the excess does not
  contribute response feedback. No truncation occurred in the 10- or 15-minute
  pilots, but longer runs may encounter it on pathological inputs.

## Sources for the report and slides

The report's pipeline diagram follows Section IV and Figure 2 of Zhu et al.,
[*LSPFuzz: Hunting Bugs in Language Servers*](https://doi.org/10.1109/ASE63991.2025.00183).
Its coverage chart uses [the six run counts](report-data.csv). For the paper comparison, I took each server's edge counts from Table IV
and divided the LSPFuzz count by the LSP2D count. See the [six-hour findings](VALIDATION_6H_FINDINGS.md) for
which stats and summaries were available.

Slides 3 and 4 show Figures 3 and 2 from the [author preprint](https://scholar.henryhc.net/files/publications/2025/ASE2025-LSPFuzz.pdf#page=4).
The preprint carries a personal-use notice.

The Mux hover example refers to the [hover handler in the pinned Mux compiler](https://github.com/muxlang/mux-compiler/blob/e0f4d43bd6e51bb48d428bf8ca174415294d08e9/mux-compiler/src/lsp.rs#L1733-L1778).
