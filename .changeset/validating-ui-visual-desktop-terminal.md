---
"@ian-pascoe/skills": patch
---

Updated `validating-ui` (and `setup-ian-pascoe-skills`) to visually validate desktop apps and terminal apps alongside web and Electron apps: adds `terminal-control` (`termctrl`) as the primary PTY driver for terminal apps (with `agent-desktop` in a dedicated terminal window as fallback or for GUI-terminal-specific rendering), loads both `agent-desktop` guides (`desktop` and `platform`), passes `agent-desktop` head screenshots to `impeccable` for webview desktop apps without CDP, and requires direct visual screenshot inspection (head vs base) before fixing and after fixes for every rendered surface.
