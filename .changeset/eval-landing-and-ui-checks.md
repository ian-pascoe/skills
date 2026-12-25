---
"@ian-pascoe/skills": patch
---

Add a trivial standalone change fast-path in `landing` to skip dual-axis review subagents when a diff touches zero executable code or config, and require full rendered-media inspection (frames, duration, dimensions, audio sync and sample rate) before hand-back in `validating-ui`.
