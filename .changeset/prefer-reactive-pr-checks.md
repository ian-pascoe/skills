---
"@ian-pascoe/skills": patch
---

Prefer non-blocking reactive PR watch tools over blocking shell polling across `code-host`, `landing`, `approaching`, and `lane-landing`: establish a 3-tier check hierarchy in `code-host` and its GitHub reference (reactive watch → instant JSON read → `--watch --fail-fast` fallback, banning hand-rolled `sleep` loops and `gh run watch`), instruct delegated subagents to hand back PR URL, head SHA, and state instead of blocking on CI, and reinforce targeted-check-first verification in `landing`'s Build phase.
