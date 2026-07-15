---
description: Uruchamia pełny growth pipeline (badanie -> copy -> media -> wersja robocza w Postiz) dla podanego tematu
argument-hint: <temat lub cel kampanii>
---

Run the growth-pipeline skill end to end for: $ARGUMENTS

Follow the four stages defined in the growth-pipeline skill
(skills/growth-pipeline/SKILL.md), in order:

1. **Research** — query the available Agent Reach channels for what is
   actually being said about the topic right now. Verify channel health
   with `agent-reach doctor --json` first; skip (and say so) any channel
   without a live session instead of inventing findings.
2. **Strategy & copy** — read `campaign-config.md`; dispatch one platform
   specialist agent per priority platform with the research findings and
   brand constraints. Collect platform-native copy + a media brief.
3. **Media** — generate visuals from the brief with the connected
   image/video tool, if one is available. Skip gracefully if none is.
4. **Publish** — upload media via `postiz upload`, then create posts as
   **drafts** (`-t draft`) in Postiz. NEVER schedule or publish live
   unless the user explicitly asked for live publishing in this run.

Finish by listing the created draft IDs and where to review them
(http://localhost:4007).
