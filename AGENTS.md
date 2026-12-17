# AGENTS.md — Anand Mayo Website Guide

Static HTML5 + CSS3 + vanilla JS website hosted on GitHub Pages (`anandmayo.in` via `CNAME`). No build step or package manager.

## Structure
- `/` (`index.html`): Hero, dynamically loaded Latest Mantra (`#latest-mantra`), and Core Philosophy (`#philosophy`) with `Both | हिंदी | English` toggle.
- `/anand-mayo-mantra/` (`index.html` + `<slug>.html`): Mantra explorer grid + individual mantra pages (`veer-mayo.html`, `purna-mayo.html`, `ram-mayo.html`).
- `/jaaps/` (`jaaps/index.html`): Filterable Jaap & Path collection with YouTube embeds and meanings.
- `/sadhana/` (`sadhana/index.html`): 3-step Sadhana guide + 528 Hz Web Audio stillness timer.
- `/kalyan-ayu/` (`kalyan-ayu/index.html`): Kalyan Aayu wellness & research listings.
- `/about/` (`about/index.html`): Redirects to `/#philosophy`.
- `style.css`: Shared theme (royal navy `#0f2454`, saffron gold `#e08e1b`, warm cream `#fffcf5`, chakra gradient).
- `assets/`: Transparent circular PNG logos (`anand-mayo-logo.png`, `kalyan-aayu-logo.png`).

## URL & Navigation Rules
- Always use clean root-relative GitHub Pages URLs (`/`, `/anand-mayo-mantra/`, `/jaaps/`, `/sadhana/`, `/kalyan-ayu/`, `/anand-mayo-mantra/<slug>`)—never `index.html` or `.html` in `href`.
- Header, mobile drawer, and 3-column footer are duplicated across the 8 HTML pages; keep them in sync if editing navigation or footer links.

## How to Add a New Mantra
1. **Create the mantra page:** Copy `anand-mayo-mantra/ram-mayo.html` to `anand-mayo-mantra/<slug>.html`.
   - Use **only the 3 unique words** of the mantra as the `<title>` and `.page-banner h1` (e.g., `वीरमयो • गंभीरमयो • महावीरमयो`). Do not add terms like "दिव्य ध्यान साधना" or "ध्यान गीत मंत्र".
   - Update `.pill-badge` (`आनंदमयो मंत्र • 04`), YouTube `<iframe>` (`youtube-nocookie.com/embed/<ID>?rel=0`), `.mantra-verse`, `.mantra-translit`, `data-copy`, `.meaning-block` (Hindi & English), and prev/next links.
2. **Add a card in `/anand-mayo-mantra/index.html`:**
   - Use `.pillar-card.pillar-card-clickable` with `.card-stretched-link` on the 3-word heading pointing to `/anand-mayo-mantra/<slug>`.
   - Include `.mantra-box` (Devanagari + transliteration) and `.card-action.card-action-front` with the **Watch Short ↗** YouTube link. Do **not** add Open/Copy buttons or extra description text.
3. **Update the homepage Latest Mantra pointer:**
   - In `index.html`, change `data-latest-mantra="/anand-mayo-mantra/<slug>.html"` on `#latest-mantra`. The homepage script automatically pulls the title, video, verse, and meaning from that file—never hardcode mantra content in `index.html`.
