# Olea — Wood-Fired Mediterranean

A single-page restaurant website for Olea, a coastal Mediterranean wood-fired kitchen.
Static HTML/CSS/JS with no build step and no dependencies.

**Live site:** https://erfan-e12.github.io/olea-restaurant/

## Sections

- Hero with hand-drawn SVG olive-branch mark
- Three pillars — Live Fire, Seasonal & Local, Coastal Pantry
- Tabbed menu — Small Plates, Mains, Wood-Fired, Desserts, Drinks
- Visit — address, phone, email, hours, reservation card
- Footer with hours and social links

## Run locally

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173

## Structure

Everything lives in `index.html` — markup, styles, and the menu-tab script.
Fonts (Bodoni Moda, Jost) load from Google Fonts; all icons and artwork are inline SVG.
