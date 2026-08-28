# neurise-web

Router stacku przeglądarkowego Neurise. Jeden skill `neuriseweb`, który przy każdej pracy z przeglądarką najpierw ustala środowisko, potem dobiera narzędzie, dopiero potem działa.

## Instalacja

Sesje chmurowe (claude.ai/code) **nie czytają** `~/.claude/skills/` z Twojej maszyny, a komenda `/plugin` w nich nie istnieje. Dlatego drogi są trzy, zależnie od tego, gdzie skill ma być widoczny.

### 1. Terminal lokalny - plugin z marketplace

```
/plugin marketplace add neurise-io/neurise-adseo
/plugin install neurise-web@neurise-adseo
```

### 2. Każda sesja na claude.ai/code - upload skilla na konto claude.ai

Najszersza droga: skill ładuje się wtedy w **każdej** sesji chmurowej i w Cowork, niezależnie od repozytorium.

1. claude.ai → Ustawienia → Capabilities → włącz "Code execution and file creation".
2. Ustawienia → Customize → Skills → wgraj `neuriseweb.zip` (ZIP z katalogiem `neuriseweb/` w korzeniu).
3. Przełącz skill na ON.

Ten sam skill można potem ściągnąć do terminala lokalnego:

```
CLAUDE_CODE_SYNC_SKILLS=1 claude -p "List the skills you have available"
```

### 3. Konkretne repo - wersja projektowa

Skill tylko dla jednego projektu, w sesji lokalnej i chmurowej:

```
<repo>/.claude/skills/neuriseweb/SKILL.md   (+ interaction-skills/)
```

Albo, żeby zaciągnąć cały plugin przy starcie sesji chmurowej, w `<repo>/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "neurise-adseo": { "source": { "source": "github", "repo": "neurise-io/neurise-adseo" } }
  },
  "enabledPlugins": { "neurise-web@neurise-adseo": true }
}
```

Uwaga na kolizje nazw: skill zsynchronizowany z claude.ai jest pomijany, gdy nazwa `neuriseweb` jest już zajęta przez skill projektowy, osobisty albo pluginowy. Lokalnie to nie szkodzi, bo treść jest ta sama.

## Co robi

- **Wykrywa środowisko.** Sesja lokalna (Windows, jest `browser-harness`) dostaje pełny stack z zalogowaną przeglądarką użytkownika. Sesja chmurowa (sandbox claude.ai/code) dostaje osobną tabelę narzędzi i jasny komunikat, że do przeglądarki użytkownika nie sięgnie.
- **Dobiera narzędzie do zadania.** Praca za loginem → browser-harness po CDP. Testy E2E → Playwright. Konsola, network, Core Web Vitals → Chrome DevTools MCP. Publiczny odczyt → zwykły `curl`/WebFetch bez uruchamiania przeglądarki.
- **Zna przepis połączenia z Cometem** (odczyt `DevToolsActivePort`, `BU_CDP_WS`, popup Allow) razem z pułapkami Windows: sandbox nieświadomy procesów, procesy ginące ze `Start-Process`, BOM z pipe'a PowerShella.
- **Dowozi 18 interaction-skills** na trudne mechaniki: iframe'y, shadow DOM, uploady, dropdowny, dialogi, nagrywanie wideo z sesji.

## Licencje

Skill: MIT (Neurise).
Katalog `skills/neuriseweb/interaction-skills/` pochodzi z [browser-use/browser-harness](https://github.com/browser-use/browser-harness), licencja MIT.
