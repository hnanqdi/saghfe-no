# saghfe-no

Saghfe No Architecture Studio Website — استودیو معماری و طراحی داخلی سقف نو

Static website for Saghfe No, an architecture & interior design studio in Tehran (RTL, Persian).

## Pages

- `index.html` — Homepage (صفحه اصلی)
- `about.html` — About Us (درباره ما)

## Tech

- Static HTML, Tailwind CSS v3 (compiled locally, see `assets/css/input.css` + `tailwind.config.js`)
- No runtime JS framework; interactions (mobile drawer, service/approach hover previews, testimonial tabs, consultation form UI) are inline vanilla JS
- Fonts (Vazirmatn, Cormorant Garamond, Material Symbols) and imagery are loaded from remote CDNs

## Development

```bash
npm install
npm run build     # compiles assets/css/style.css (minified)
npm run dev       # watch mode
npm run preview   # serves the site at http://localhost:4173
```

`assets/css/style.css` is committed so the site also works opened directly from disk; CI rebuilds it on deploy.

## Deployment (GitHub Pages)

`.github/workflows/deploy.yml` builds the CSS and publishes a clean `_site/` artifact (HTML + CSS + favicon) to GitHub Pages on every push to `main`, or via manual `workflow_dispatch`.

One-time setup on GitHub: **Settings → Pages → Source → GitHub Actions**.

## Placeholders to replace before launch

- Consultation form has no backend — submissions only toggle a client-side success state. Wire `#consultation-form` to a real endpoint if/when one exists.
- Homepage shows sample contact data (`+98 21 0000 0000`, `studio@saghfeno.ir`); About shows `[...]` editable placeholders for address, founding year, team members/bios, and studio contact details.
- Statistics on the homepage are labeled as فرضی (sample data).
- Testimonials are marked as دیدگاه فرضی (sample quotes).
- Social links are `#contact` self-links.
- Imagery is hosted on Google-hosted Stitch CDN URLs (`lh3.googleusercontent.com`); consider mirroring the ~30 images into the repo and switching `src`/`data-*-img` attributes to local paths for long-term reliability.
