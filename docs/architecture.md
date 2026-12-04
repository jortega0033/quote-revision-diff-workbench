# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `quote_revision_diff_workbench/server.py` | QD-01 | Loopback entry point and static resource allowlist. |
| `quote_revision_diff_workbench/contracts.py` | QD-01 | Define ordered quote trees and cent fields. |
| `quote_revision_diff_workbench/alignment.py` | QD-02 | Align ordered child lists exactly. |
| `quote_revision_diff_workbench/patch.py` | QD-03 | Replay edits and calculate quote deltas. |
| `quote_revision_diff_workbench/oracle.py` | QD-04 | Check small quote pairs independently. |
| `quote_revision_diff_workbench/browser.py` | QD-05 | Build quote comparison and review screens. |
| `quote_revision_diff_workbench/verification.py` | QD-06 | Connect offline script and report export. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
