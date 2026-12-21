# BALDUR HUNT — Web Assets Pack

Arhivă cu elemente decupate din cele 7 concepte vizuale, captura originală a hărții, meniul și logo-ul.

## Structură
- `00_reference/` — 9 PNG
- `01_brand/` — 4 PNG
- `02_maps/` — 16 PNG
- `03_banners/` — 14 PNG
- `04_relics/` — 50 PNG
- `05_cards/` — 53 PNG
- `06_shop_items/` — 12 PNG
- `07_inscription_fragments/` — 17 PNG
- `08_ui_components/` — 41 PNG
- `09_previews/` — planșe de previzualizare cu numele și dimensiunile asseturilor.
- `assets_manifest.json` / `.csv` — index complet cu ID, cale, sursă, coordonate de crop, dimensiuni și tip.

## Integrare
Copiază directoarele de asseturi în `public/assets/baldur/`. Exemple:

```html
<img src="/assets/baldur/01_brand/baldur_logo_512.png" alt="BALDUR">
<img src="/assets/baldur/04_relics/market/tidekeepers_ring.png" alt="Tidekeeper's Ring" loading="lazy">
```

Folosește `04_relics`, `06_shop_items`, `07_inscription_fragments` pentru artă și `05_cards`, `08_ui_components` ca referințe de design. Numele sunt lowercase snake_case, grupate după pagină. Aceeași relicvă poate exista în mai multe variante, păstrate separat.

## Calitate și limite
- PNG fără pierderi, crop la rezoluția nativă; nu am mărit artificial imaginile.
- Sursele sunt mockup-uri raster aplatizate, nu fișiere cu straturi. Obiectele includ fundalul original, iar unele cropuri conțin margini, etichete sau efecte grafice. Nu au transparență reală; nu există artă independentă ascunsă în mockup.
- Cropurile mici au rezoluție limitată de sursă. Pentru artă 512/1024 px izolată este necesară recrearea individuală a asseturilor.
- Textele, prețurile, soldurile și recompensele din mockup-uri sunt demonstrative, nu valori live. Reconstruiește textele, interacțiunile și prețurile în cod.
- Nu include implementarea funcțională, contracte smart sau tranzacții.
- Originalele sunt păstrate și ca fișiere nemodificate în `00_reference/original_files/`.
