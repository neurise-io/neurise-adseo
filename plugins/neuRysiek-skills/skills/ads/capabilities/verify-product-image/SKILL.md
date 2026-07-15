---
name: verify-product-image
description: Bramka QC dla wygenerowanego statycznego obrazu reklamowego — zweryfikuj, że plik się otwiera, odpowiada żądanym wymiarom, pokazuje właściwy produkt/temat (właściwy kształt, kolor, etykieta, logo) i nie ma zniekształconego tekstu ani poważnych artefaktów. Zapisuje pass/fail/needs-human w verification.md. Używane jako ostatnia kontrola w przepływie remiksu statycznych reklam przed wysyłką.
---

# verify-product-image

Verify image files open, match requested dimensions, show the requested subject/product, and have no severe artifacts.

## Checks

- Confirm required input files exist.
- Confirm output files or written plans match the skill contract.
- **Product/asset:** the featured hero is the brand's real product (or app UI for SaaS), matching the
  kit asset — not a mascot, logo, or placeholder standing in for the product.
- **Brand alignment:** colours come from the intended source (the reference's palette for
  `style_source: template`, the kit's documented `colors` for `brand`) — **no invented/off-brand
  colour** (e.g. an accent pulled off a logo or mascot). Typography matches the kit's fonts.
- **Text/logo:** copy and label text are real and correctly spelled; any logo is the brand's correct,
  undistorted mark.
- Record pass, fail, skipped, blocked, or needs human review in `verification.md`.
