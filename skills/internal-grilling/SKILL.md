---
name: internal-grilling
description: Grill a plan internally, answering your own questions down its whole design tree and escalating only what needs the user. Use when the user wants a plan stress-tested without being interviewed.
---

Run the `grilling` skill as an internal dialogue: walk the whole design tree yourself, and put to the user only what `escalating-to-user` escalates. Both skills hold except where this skill overrides them.

## 1. Walk the design tree

Work the tree to exhaustion without pausing between rounds. For every decision on the current frontier:

1. **Resolve facts first.** Inspect the codebase directly for local facts; when a load-bearing decision rests on a public fact, look it up with the `research` skill and make its findings file the decision's artifact.
2. **Play devil's advocate.** Name the strongest concrete alternative, argue seriously against your favourite, then make the call (or escalate it under `escalating-to-user` with a provisional answer).
3. **Expand child branches.** Add every sub-decision, edge case, failure mode, and boundary unblocked by your call to the tree, recompute the frontier, and continue.

Done when the frontier is empty: every branch has been walked down to concrete choices, with no unexamined edge cases or silently assumed defaults.

## 2. Present the ledger

Present `escalating-to-user`'s ledger with the design tree as its `## 🌳 Decisions`.
