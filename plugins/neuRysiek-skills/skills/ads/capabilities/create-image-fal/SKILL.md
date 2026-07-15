---
name: create-image-fal
description: Wygeneruj lub edytuj obraz za pomocą dowolnego modelu obrazów FAL (nano-banana edit, gpt-image, flux, ...), KIEROWANE PRZEZ fal-proxy, dzięki czemu opłata obciąża agenta Ads. image_urls muszą być publicznymi URL-ami (orkiestrator hostuje lokalne referencje produktu przez MCP upload->presign). Przepis (recipe) wskazuje model + prompt. Użyj do klatek kluczowych (keyframes), transformacji flat-cover, edycji hero produktu. (Dla rodziny OpenAI gpt-image istnieje też dedykowane create-image-gpt-image-fal.)
status: active
---

# create-image-fal

Generate or edit an image via any FAL image model (nano-banana edit, gpt-image, flux, ...), ROUTED THROUGH THE fal-proxy so it bills the Ads agent. image_urls must be public URLs (orchestrator hosts local product refs via MCP upload->presign). The recipe names the model + prompt. Use for keyframes, flat-cover transforms, product hero edits. (For the OpenAI gpt-image family specifically, create-image-gpt-image-fal also exists.)

## Run
gen_image.py --model fal-ai/nano-banana/edit --payload '{...}' --out keyframe.png — bills the agent; returns the *.fal.media URL.

## Contract
- Paid calls route through the GooseWorks proxies (bills the Ads agent) via the
  bundled `media_proxy.py` — never a provider SDK's default host.
- The template recipe (DB) supplies the model + params; this capability is generic.
