# Quote Revision Diff Workbench

Small contractor and studio estimate revision review. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8855/ in Chrome.

    python -m quote_revision_diff_workbench serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline quote comparison engine with an optimal hierarchical patch and exact cent deltas. Extend it to cross-section moves, three-way revisions and reproducible client change summaries.

**Score.** Count nonoptimal patches, wrong reconstructed trees and incorrect cent deltas on independently checked quote pairs. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Explain quote revisions with an exact replayable edit script. Match the minimum edit cost and reconstruct the target exactly for 260 independent quote pairs. The example changes two items in the script and adds 750 cents. | 81 | [#1](https://github.com/jortega0033/quote-revision-diff-workbench/issues/1) |
| 2 | Cross-section moves. Sixty moved-line pairs match independently scored edit scripts. | 90 | [#9](https://github.com/jortega0033/quote-revision-diff-workbench/issues/9) |
| 3 | Three-way quote revisions. Seventy merge cases preserve every resolved line and cent. | 91 | [#10](https://github.com/jortega0033/quote-revision-diff-workbench/issues/10) |
| 4 | Cost and quantity formats. Fifty exact rational line calculations reproduce their expected totals. | 85 | [#11](https://github.com/jortega0033/quote-revision-diff-workbench/issues/11) |
| 5 | Multi-quote comparisons. Forty change series rebuild every published target revision. | 88 | [#12](https://github.com/jortega0033/quote-revision-diff-workbench/issues/12) |
| 6 | Client change bundles. Thirty archived bundles reproduce each printed delta from source snapshots. | 88 | [#13](https://github.com/jortega0033/quote-revision-diff-workbench/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 523 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/quote-revision-diff-workbench/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
