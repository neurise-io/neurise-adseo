---
name: growth-pipeline
description: >
  Kompleksowy (end-to-end) pipeline marketingowy AI: badanie trendów (Agent Reach) ->
  strategia i copy (subagenci marketingowi) -> grafiki/wideo (Twój generator mediów) ->
  planowanie i publikacja (Postiz). Użyj, gdy użytkownik prosi: "run a campaign"
  (uruchom kampanię), "post about X across platforms" (opublikuj o X na różnych
  platformach), "research and post" (zbadaj i opublikuj) lub odwołuje się do tego
  pipeline'u po nazwie.
  NIE do: jednorazowych postów na pojedynczą platformę z już napisaną treścią (wywołaj
  Postiz bezpośrednio) ani jednorazowego generowania obrazów/wideo bez etapu publikacji.
---

# Growth Pipeline — Research → Copy → Media → Publish

Four stages, each backed by an installed tool. This skill is the
routing/sequencing logic only — it owns no credentials and no business
strategy. Read `campaign-config.md` in this directory first; it holds the
brand/niche/voice inputs that shape every stage below.

## Stage 1 — Research (Agent Reach)

Pull what's actually being said right now, don't invent trends.

```bash
agent-reach doctor --json          # confirm which backends are live before relying on them
opencli twitter search "<topic>" -f yaml
opencli reddit search "<topic>" -f yaml
opencli instagram search "<topic>" -f yaml
mcporter call 'linkedin-scraper.search_companies(keywords: "<topic>")'
yt-dlp --write-auto-sub --skip-download -o "/tmp/%(id)s" "<youtube-url>"
```

Summarize: 3-5 concrete angles/hooks actually being discussed, with source
links. Do not fabricate data points if a channel is `[!]`/`[X]` in `doctor` —
say so and skip it rather than guessing. Note: `doctor` only checks the
backend responds, not that a login session exists — verify with a real query.

## Stage 2 — Strategy & Copy (marketing subagents)

This kit ships 56 specialist agents in `agents/` (installed to
`~/.claude/agents/`). Dispatch via the Agent tool, one per target platform
from `campaign-config.md`:

| Platform | Agent |
|---|---|
| Twitter/X | `Twitter Engager` |
| LinkedIn | `LinkedIn Content Creator` |
| Instagram | `Instagram Curator` |
| TikTok | `TikTok Strategist` |
| Reddit | `Reddit Community Builder` |
| Cross-platform coordination | `Social Media Strategist` |
| SEO/content angle | `SEO Specialist`, `Content Creator` |

Give each agent: the Stage 1 research findings, the brand voice / audience /
constraints from `campaign-config.md`, and ask for platform-native copy
(respecting character limits and tone norms) plus an image/video brief for
Stage 3.

If a listed agent is missing, write the copy directly but still produce one
platform-native variant per platform — never one generic text cross-posted
everywhere.

## Stage 3 — Media (your generator)

Generate visuals from the Stage 2 brief with whatever image/video tool is
connected (Higgsfield, fal.ai, local SD — anything that outputs a file).
Confirm the file exists locally before handing to Stage 4.

## Stage 4 — Schedule & Publish (Postiz, local Docker)

Postiz runs locally (container `postiz`, UI+API at `http://localhost:4007`).
Auth lives in `~/.postiz/credentials.json`. No env vars needed.

```bash
postiz integrations:list           # verify backend is up + get integration IDs
postiz upload <media-file>         # REQUIRED before posting media — external URLs get rejected
postiz posts:create -c "<copy>" -m "<uploaded-path>" -s "<ISO8601 datetime>" -i "<integration-id>"
```

If the CLI returns 502: the backend process inside the container can hang on
boot — fix with `docker exec postiz pm2 restart backend`, wait ~60s.

## Hard rules

1. **Never accept or store plaintext account passwords.** Every stage
   authenticates itself: Agent Reach via browser session reuse, Postiz
   accounts via OAuth inside the Postiz dashboard, media tools via their own
   keys. If a password shows up in a user message, don't use it — tell the
   user to rotate it and point them at the right OAuth/login flow instead.
2. **Default to draft (`-t draft`), not live-publish**, unless the user has
   explicitly said to post live for this run.
3. **Don't fabricate research** — if a channel is unavailable, say so instead
   of inventing findings for it.
