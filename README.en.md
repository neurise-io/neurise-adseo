🇵🇱 [Czytaj po polsku](README.md) · 🇬🇧 English (this page)

# Neurise AdSEO

Claude Code plugin marketplace by **Neurise** - a complete marketing
workshop: ad audits, SEO, content production, creative generation,
and 245 operational tools. Six plugin families in one repo.

**🗺️ [Interactive package map →](https://neurise-io.github.io/neurise-adseo/)** - what does what, on one page.

## Installation (Claude Code)

In any Claude Code session:

```
/plugin marketplace add neurise-io/neurise-adseo
```

Then install the families you want (or all of them):

```
/plugin install neurise-adseo@neurise-adseo      # core: pipeline + 56 agents
/plugin install neurise-ads@neurise-adseo        # ad audits (8 platforms)
/plugin install neurise-seo@neurise-adseo        # SEO (Polish-language output)
/plugin install neurise-blog@neurise-adseo       # content / blog
/plugin install neurise-banana@neurise-adseo     # image generation
/plugin install neuRysiek-skills@neurise-adseo   # 245 operational skills
```

Works in the CLI, the desktop app, and Claude Code in the browser (claude.ai/code).

## Families

| Family | What it does | Contents |
|---|---|---|
| **neurise-adseo** | Research to copy to media to publish pipeline, plus expert personas | 56 agents, 3 skills, `/growth-pipeline` command |
| **neurise-ads** | Paid ad audit and optimization (250+ checks) | 10 agents, 23 skills |
| **neurise-seo** | Full SEO: technical, content, schema, local, AI/GEO | 20 agents, 33 skills (Polish-language output) |
| **neurise-blog** | Content production: FLOW, clusters, multilingual publishing | 5 agents, 30 skills |
| **neurise-banana** | Image generation (creative director) | 1 agent, 1 skill |
| **neuRysiek-skills** | Operational tools: leads, research, outreach, sales | 245 skills, 13 categories |

Note: neurise-seo currently produces Polish-language output.

## A note on the environment

Some skills call local tools (publishing via Postiz, research via Agent
Reach/OpenCLI, Docker). The analytical and creative stages (audits,
strategy, copy, briefs, plans) work everywhere - stages that need local
CLIs require installing them separately on your own machine.

## Licenses

The package includes open source components under the MIT license. Required
legal notices: [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) and per
family in `plugins/*/legal/`.

---
Published by **Neurise** - https://neurise.io
