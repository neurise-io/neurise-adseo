---
name: create-vo-elevenlabs
description: Wygeneruj klip lektorski (VO) przez ElevenLabs text-to-speech, KIEROWANE PRZEZ elevenlabs-proxy, dzięki czemu opłata obciąża agenta Ads. Id głosu + tekst skryptu pochodzą z przepisu szablonu (template recipe). Użyj do mówionej narracji formatów wideo-reklam opartych na VO (cgi-app-sizzle, flat-vector-explainer, hypermotion). Nigdy nie wywołuj ElevenLabs bezpośrednio — wymagana jest atrybucja przez proxy.
status: active
---

# create-vo-elevenlabs

VO via the elevenlabs-proxy (bills the Ads agent). `gen_vo.py --text "..." --voice <id> --out vo.mp3`.
The template recipe supplies the voice + text; paid call routes through media_proxy.
