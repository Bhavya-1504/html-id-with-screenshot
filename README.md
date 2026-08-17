# HTML ID Extractor — Depth-First Hover + CSV

For each URL:
- Accept OneTrust cookies when available.
- Traverse `link_` elements in DOM depth-first order:
  parent -> child -> grandchild -> next parent.
- Fully reset hover after each screenshot.
- Re-open the exact parent/child hover chain for the next target.
- Capture one image per exact ID-bearing element.
- Do not add text to screenshots.
- Generate a CSV with:
  - id
  - section (`header`, `footer`, `body`)
  - href
  - element_text
  - tag
