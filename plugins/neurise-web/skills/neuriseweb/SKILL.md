---
name: neuriseweb
description: "Router stacku przeglądarkowego Neurise: dobiera narzędzie (browser-harness/CDP, Playwright, Chrome DevTools MCP) do zadania. Użyj przy pracy z przeglądarką: automatyzacja, audyt, debug."
---

# neuriseweb - stack przeglądarkowy Neurise

Zasada: **najpierw ustal środowisko, potem wybierz narzędzie z tabeli, dopiero potem działaj.**
Zwykły odczyt publicznej strony = `curl` / WebFetch. Przeglądarka tylko gdy trzeba: interakcja, zalogowana sesja, JS-rendering, obejście bot-protection.

## Krok 0: gdzie jesteś?

Środowisko zmienia dostępny stack. Sprawdź, zanim cokolwiek zaplanujesz:

```bash
uname -s; echo "---"; command -v browser-harness || echo "brak browser-harness"
```

- **Windows_NT / MINGW / MSYS + jest `browser-harness`** → sesja **LOKALNA** na maszynie usera. Cały stack dostępny, łącznie z jego zalogowaną przeglądarką. Idź do „Tabela A".
- **Linux, brak `browser-harness`, brak `C:\Users\Admin`** → sesja **CHMUROWA** (claude.ai/code, sandbox). **Nie masz dostępu do przeglądarki usera** - jego Comet, zalogowane sesje, ciasteczka i panele klientów są poza zasięgiem. Idź do „Tabela B" i nie obiecuj rzeczy niewykonalnych.

Nigdy nie zgaduj: sprawdź komendą. Jeśli w sesji chmurowej user prosi o coś wymagającego jego zalogowanej przeglądarki (panel Google Ads, GSC, WP-admin), powiedz wprost, że to zadanie na sesję lokalną, i zaproponuj część wykonalną (analiza kodu, przygotowanie skryptu, audyt publicznego URL-a).

## Tabela A - sesja lokalna (pełny stack)

| Zadanie | Narzędzie | Dlaczego |
|---|---|---|
| Praca w ZALOGOWANEJ przeglądarce usera: panele klientów (Google Ads, GSC, WP-admin), portale, rzeczy za loginem | **browser-harness → Comet** | pełne CDP na realnej sesji, self-healing, nagrywanie |
| Testy E2E, powtarzalne asercje, formularze, wiele przeglądarek | **Playwright MCP** (`playwright-comet` w `.mcp.json`) | drzewo dostępności, deterministyczne selektory |
| Debug strony: konsola, network, performance, Core Web Vitals, trace | **chrome-devtools-mcp** (plugin) | to narzędzie do „obserwuj", nie do „działaj" |
| Szybki klik/odczyt w Chrome z rozszerzeniem Claude | **claude-in-chrome** | zero setupu, ale NIE otwiera `chrome://` |
| Podgląd dev-servera projektu | **Claude Browser pane** (`preview_start` + `launch.json`) | wbudowana weryfikacja zmian |
| Research, strona-jako-CLI, masowe odczyty | **OpenCLI / Agent Reach** | omija ręczne klikanie |

Konflikt? Priorytet: dedykowany MCP aplikacji → harness/Playwright → claude-in-chrome → computer-use (ostateczność).

## Tabela B - sesja chmurowa (claude.ai/code)

| Zadanie | Narzędzie | Uwaga |
|---|---|---|
| Odczyt publicznej strony, dokumentacji, research | **WebFetch / WebSearch / `curl`** | pierwszy wybór, najtańszy |
| Audyt HTML/SEO publicznego URL-a, sprawdzenie meta/schema | `curl` + parsowanie w repo | pełny render nie zawsze potrzebny |
| Render JS, screenshot, test E2E strony PUBLICZNEJ | **Playwright headless w sandboxie** (`npx playwright install chromium`) | świeże środowisko, brak ciasteczek usera |
| Podgląd dev-servera z repo | preview / port forwarding sesji | działa, bo serwer stoi w sandboxie |
| Cokolwiek za loginem usera | **NIEDOSTĘPNE** | zaplanuj i oddaj do sesji lokalnej |

Nie próbuj w chmurze: `BU_CDP_WS` do localhost usera, `chrome://inspect`, `claude-in-chrome`, odczytu `DevToolsActivePort`. To adresy na maszynie usera, nie w sandboxie.

## browser-harness - przepis połączenia z Cometem (tylko lokalnie)

User używa **Comet (Perplexity)**, nie Chrome. Harness odpalaj **z wyłączonym sandboksem** narzędzia Bash/PowerShell.

1. Sprawdź, czy Comet wystawia CDP: przeczytaj `%LOCALAPPDATA%\Perplexity\Comet\User Data\DevToolsActivePort` - linia 1 to port, linia 2 to ścieżka websocketu.
2. Jeśli pliku brak albo port martwy: poproś usera, żeby w Comecie wszedł na `chrome://inspect/#remote-debugging`, zaznaczył „Allow remote debugging for this browser instance" i kliknął **Allow**.
3. Ustaw `BU_CDP_WS=ws://127.0.0.1:<port><ścieżka>`. Po każdym restarcie Cometa adres się zmienia - odczytaj na nowo i zrób `browser-harness --reload`.
4. Przy każdym nowym połączeniu Comet pokazuje popup **Allow** - uprzedź o tym usera, bo bez kliknięcia komenda wisi.
5. Test: `browser-harness` z heredoc, `new_tab("https://example.com")` + `print(page_info())`. Marker 🐴 w tytule = połączone.
6. `browser-harness --doctor` pokazuje „chrome running FAIL", bo nie zna Cometa. To fałszywy alarm - liczy się realny test z punktu 5.

Pułapki Windows:
- Sandbox narzędzi nie widzi procesów ani localhosta → fałszywe „chrome not running".
- Procesy ze `Start-Process` giną razem z komendą → uruchamiaj przeglądarkę przez WMI: `Invoke-CimMethod -ClassName Win32_Process -MethodName Create`.
- Pipe z PowerShell dokleja BOM i wywala `SyntaxError: invalid non-printable character U+FEFF` → używaj heredoc w Bash.

## Interaction-skills

Gdy utkniesz na mechanice przeglądarki, **najpierw** przeczytaj odpowiedni plik z katalogu `interaction-skills/` obok tego SKILL.md:

`connection` · `cookies` · `dialogs` · `downloads` · `uploads` · `drag-and-drop` · `dropdowns` · `iframes` · `cross-origin-iframes` · `shadow-dom` · `scrolling` · `screenshots` · `tabs` · `viewport` · `network-requests` · `print-as-pdf` · `profile-sync` · `make-video`

Przykłady: upload pliku → `uploads.md`; niestandardowy select → `dropdowns.md`; element w iframe → `iframes.md`; wideo z sesji → `make-video.md`.

## Higiena

- Strony klientów to **produkcja**: żadnych zmian destrukcyjnych bez wyraźnego potwierdzenia.
- Hasła i dostępy: wyłącznie menedżer haseł. Nigdy nie wpisuj credentiali samodzielnie ani nie zapisuj ich w plikach.
- Konto robocze do narzędzi SEO: `biuro@neurise.io`.
- Zamknij karty, które sam otworzyłeś.
- Nowe pułapki dopisuj do tego skilla i do pamięci projektu - następna sesja nie ma odkrywać ich od nowa.

---

Katalog `interaction-skills/` pochodzi z projektu [browser-use/browser-harness](https://github.com/browser-use/browser-harness) (licencja MIT).
