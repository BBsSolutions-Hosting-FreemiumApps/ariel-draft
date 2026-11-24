# ariel-draft

---

# Ohm Sweet Home — one-page website (concept / proefdraft)

Single-page draft website for **Ohm Sweet Home — Sound Journeys for Teams & Special Events**.
Open `index.html` in a browser, or publish this folder via **GitHub Pages** (Settings → Pages → Deploy from branch → root → Save). The link can then be printed on the flyers.

> Status: **concept / proefdraft** — visible in the banner on top of the page. Contact forms are demo forms (not connected to a mailbox yet).

## Pages (sections)

1. **Home** (`#home`) — hero with team photo + headline "Team experiences that create a ripple effect into the future of your company." + CTAs.
2. **About** (`#about`) — Ariël & Hero.
3. **Team Experiences** (`#experiences`) — "Sound Journeys for Teams & Special Events", singing-bowl photo, full copy, placeholder for practical details (duur · benodigdheden · groepsgrootte) and a "Send us a message" button that links to the contact form.
4. **Contact** (`#contact`) — GET IN TOUCH, +32 479 08 51 43, info@ohmsweethome.eu, Based in Antwerp — Available worldwide, contact form (Name* / Email address* / Message*).

## Brand (from the Canva brand board)

| Name | Hex | Use |
|---|---|---|
| Bordeaux (Primary) | `#5D1837` | headlines, buttons, contact section |
| Champagne (Accent) | `#B49D6B` | accents, "Sweet" in logo, ripple arcs |
| Warm White (Basics) | `#F7F5F0` | page background |
| Antraciet (Text) | `#343434` | body text |
| Saliegroen (Natural) | `#77816A` | palette (reserved accent) |

### Fonts

- **Montserrat** (body text & UI) — free (SIL OFL), loaded via Google Fonts.
- **Advercase** (headlines & titles) — the free version of Advercase (Indieground Design) is **personal-use only**, so it cannot be embedded on a commercial website without a license. This draft therefore uses **EB Garamond** (free, SIL OFL — a close Garamond-style serif, like Advercase) for headlines. To use the real Advercase: buy the commercial license and swap the `--serif` stack in `index.html` / the Google Fonts link.

## Logo

`assets/logo.svg` is a **clean, hand-built vector logo** (no pixels): the wordmark "Ohm Sweet Home" as outlined letter paths (Ohm/Home in Bordeaux, "Sweet" larger in Champagne) above three concentric ripple arcs. `assets/logo-icon.svg` / `assets/favicon.svg` is the ripple icon only. Note: the wordmark is set in EB Garamond as a free stand-in; if you license Advercase, a designer can re-set the wordmark in it — the ripple icon is final vector and scales perfectly.

## Images

- `assets/hero.jpg` — the provided team photo (front page).
- `assets/singing-bowl.jpg` — singing-bowl photo cropped from your own pictures (rights-free, on-brand) for page 3. Can be swapped for a stock photo later.
- `assets/team-journey.jpg` — provided photo of a team sound journey (page 3).

## Design & accessibility

- Responsive editorial layout with a refined type scale, generous spacing, layered ripple motifs and subtle brand-colour image treatments.
- Keyboard-friendly mobile navigation with animated open/close states, Escape handling and visible focus styles.
- Lightweight IntersectionObserver reveals and micro-interactions; all non-essential motion is disabled when `prefers-reduced-motion` is enabled.
- WCAG AA contrast for text, form-field borders and focus rings (Bordeaux on light surfaces, light Champagne on dark ones); Dutch phrases are marked `lang="nl"`.
- Semantic landmarks, a skip link, labelled demo forms, live form-status messages and below-fold image lazy loading.
- No frameworks, external JavaScript, backend or build step; the site remains a single static HTML file with local assets.

## Files

- `index.html` — the whole site (inline CSS/JS, responsive mobile + desktop).
- `assets/` — logo SVGs, favicon, photos.
