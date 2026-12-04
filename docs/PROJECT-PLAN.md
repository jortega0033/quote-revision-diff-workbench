# Quote Revision Diff Workbench

Phase 1 of [the program](https://github.com/jortega0033/quote-revision-diff-workbench/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Explain a new quote total | Compare matching line IDs and exact cent deltas | The example adds 750 cents |
| Keep stable line identity | Retain keys and report edits in section order | Equal labels stay distinct |
| Reproduce a change set | Replay against the source digest and export it | The replay matches the target byte for byte |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 accepts one currency, up to 120 nodes across documented section and line layers, whole quantities and unit cents. Whole subtrees can be inserted or deleted. Cross-section moves are a later phase.

### Core method

1. Parse an ordered tree of sections and quote lines with stable keys. Match compatible nodes by key and kind. Updating compatible nodes costs the number of changed normalized fields. Adding or removing a subtree costs its node count. A change of parent becomes remove and insert.
2. Use ordered child-list dynamic programming for each matched node pair. Transitions delete a source subtree, insert a target subtree, or keep compatible nodes and include their child and field cost. Break equal-cost choices by stable action and key order. Preserve source and target child positions and field values in the edit script.
3. Replay the script against a checked source digest, using original node IDs and target insertion positions. Validate keys, order and target digest before saving. Calculate signed cent totals from quantities and prices and show independently recomputed per-line and section changes.

### Data contracts

- QuoteRevision holds ordered nodes and immutable revision ID. Lines have stable IDs, units, quantity and unit cents.
- Patch has source and target digests, exact cost, ordered edits and cent deltas for changed line keys.

### Local workflow and failure boundaries

Open both worked quote versions, inspect the changed quantity and new line, and export the 750-cent change. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Q1 has line A with quantity two at 500 cents and B with quantity one at 300 cents. Q2 changes A to quantity three and inserts C at one by 250 cents. The edit cost is two and the total rises from 1,300 to 2,050 cents.
2. Two rows labelled Setup with distinct keys remain distinct. Changing the labels without changing keys produces field edits.
3. A patch against the wrong source digest fails without storing a partial result.

Match the minimum edit cost and reconstruct the target exactly for 260 independent quote pairs. The example changes two items in the script and adds 750 cents.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/quote-revision-diff-workbench/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match the minimum edit cost and reconstruct the target exactly for 260 independent quote pairs. The example changes two items in the script and adds 750 cents.
2. Verify cent deltas independently and atomically reject a bad source key or patch digest.
3. In offline Chrome, compare both snapshots, inspect the changed fields, save the comparison, restart and export the same script and delta.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 QD-01 Define ordered quote trees and cent fields | The current scaffold | 13 |
| 2 | #3 QD-02 Align ordered child lists exactly | #2 QD-01 | 13 |
| 3 | #4 QD-03 Replay edits and calculate quote deltas | #3 QD-02 | 16 |
| 4 | #5 QD-04 Check small quote pairs independently | #2 QD-01 | 13 |
| 5 | #6 QD-05 Build quote comparison and review screens | #4 QD-03 | 13 |
| 6 | #7 QD-06 Connect offline script and report export | #5 QD-04, #6 QD-05 | 13 |

Freeze inputs in QD-01. The engine follows QD-02 and QD-03. Reference work in QD-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
