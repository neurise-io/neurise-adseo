# Campaign Config

Read by every stage of `growth-pipeline`. Fill in the TODO section below —
this is the part that actually shapes strategy, tone, and targeting; the
rest of the skill is just plumbing between tools.

## TODO: fill this in

```yaml
brand_or_listing: ""       # e.g. "Acme SaaS" or "apartment listing at Example St 5"
niche_or_topics: []        # e.g. ["B2B automation", "local real estate", "first-time buyers"]
target_audience: ""        # who should stop scrolling for this
brand_voice: ""            # e.g. "warm, local-expert, no corporate real-estate speak"
priority_platforms: []     # e.g. ["twitter", "linkedin", "instagram"]
posting_cadence: ""        # e.g. "3x/week" or "one campaign burst, not recurring"
hard_no: []                # topics/angles/claims to never use
```

## Why this matters

Every downstream stage reads this instead of guessing:
- Stage 1 (Agent Reach) uses `niche_or_topics` to know what to search for.
- Stage 2 (Marketing Agents) uses `brand_voice` + `target_audience` so the
  copy doesn't default to generic marketing-template tone.
- Stage 4 (Postiz) uses `priority_platforms` + `posting_cadence` to decide
  what to schedule and how often.

Without this filled in, the pipeline will ask you per-run instead of
running autonomously.
