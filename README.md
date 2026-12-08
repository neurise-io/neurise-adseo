🇬🇧 [Read in English](README.en.md) · 🇵🇱 Polski (ta strona)

# Neurise AdSEO

Marketplace pluginów Claude Code od **Neurise** — kompletny warsztat
marketingowy: audyty reklam, SEO, produkcja treści, generowanie kreacji
i 245 narzędzi operacyjnych. Sześć rodzin w jednym repo.

**🗺️ [Interaktywna mapa pakietu →](https://neurise-io.github.io/neurise-adseo/)** — co do czego służy, na jednej stronie.

## Instalacja (Claude Code)

W dowolnej sesji Claude Code:

```
/plugin marketplace add neurise-io/neurise-adseo
```

Potem zainstaluj wybrane rodziny (lub wszystkie):

```
/plugin install neurise-adseo@neurise-adseo      # rdzeń: pipeline + 56 agentów
/plugin install neurise-ads@neurise-adseo        # reklamy: audyt, plan, optymalizacja (12 platform)
/plugin install neurise-seo@neurise-adseo        # SEO (opisy PL)
/plugin install neurise-blog@neurise-adseo       # treści / blog
/plugin install neurise-banana@neurise-adseo     # generowanie obrazów
/plugin install neuRysiek-skills@neurise-adseo   # 245 skilli operacyjnych
```

Działa w CLI, aplikacji desktop i w Claude Code w przeglądarce (claude.ai/code).

## Rodziny

| Rodzina | Co robi | Zawartość |
|---|---|---|
| **neurise-adseo** | Pipeline research → copy → media → publikacja + persony ekspertów | 56 agentów, 3 skille, komenda `/growth-pipeline` |
| **neurise-ads** | Płatne reklamy: audyty oparte na źródłach, plany, kreacje, monitoring, raporty; zmiany na koncie tylko po zgodzie | 25 agentów, 34 skille |
| **neurise-seo** | Pełne SEO: techniczne, treści, schema, lokalne, AI/GEO | 20 agentów, 33 skille (PL) |
| **neurise-blog** | Produkcja treści: FLOW, klastry, publikacja wielojęzyczna | 5 agentów, 30 skilli |
| **neurise-banana** | Generowanie obrazów (dyrektor kreatywny) | 1 agent, 1 skill |
| **neuRysiek-skills** | Narzędzia operacyjne: leady, research, outreach, sprzedaż | 245 skilli, 13 kategorii |

## Uwaga o środowisku

Część skilli wywołuje lokalne narzędzia (publikacja przez Postiz, research
przez Agent Reach/OpenCLI, Docker). Etapy analityczno-twórcze (audyty,
strategie, copy, briefy, plany) działają wszędzie; etapy wymagające lokalnych
CLI wymagają ich osobnej instalacji na maszynie użytkownika.

## Licencje

Pakiet zawiera komponenty open source na licencji MIT. Wymagane noty prawne:
[`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) oraz per rodzina w
`plugins/*/legal/`.

---
Wydawca: **Neurise** · https://neurise.io
