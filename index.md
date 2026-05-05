# My Portal — Site Documentation

## Overview

A self-contained, single-file personal portal website built in HTML/CSS.  
All images are **base64-embedded** — no external asset dependencies.  
Two-page site: `index.html` (landing / card grid) and `about.html` (bio page).

---

## File Structure

```
/
├── index.html       # Landing page — card grid with links
├── about.html       # About page — bio, Air Force photo, article
└── index.md         # This documentation file
```

---

## Tech Stack

| Item | Detail |
|------|--------|
| Language | HTML5 / CSS3 (no frameworks) |
| Fonts | Google Fonts — Cinzel (headings), Lato (body) |
| Images | Base64-encoded JPEGs embedded inline |
| Hosting | Static — any host (Vercel, Netlify, GitHub Pages) |
| Dependencies | None (fully self-contained) |

---

## Design System

### Color Palette

| Variable | Hex | Usage |
|----------|-----|-------|
| `--gold` | `#c9922a` | Tags, arrows, accents |
| `--gold-light` | `#e8c06a` | Headings, nav hover |
| `--gold-pale` | `#f5e6c0` | Body heading text |
| `--gold-dark` | `#7a5410` | Borders, quote attribution |
| `--text-muted` | `#b89a60` | Body copy, descriptions |
| `--card-bg` | `rgba(10,6,2,0.72)` | Card backgrounds |
| `--card-border` | `rgba(201,146,42,0.35)` | Card borders (default) |
| `--card-hover-border` | `rgba(232,192,106,0.75)` | Card borders (hover) |

### Typography

- **Cinzel** (serif) — site title, section headings, nav links, card titles
- **Lato** (sans-serif) — body copy, descriptions, quotes

### Layout

- Fixed full-bleed background image + dark radial gradient overlay
- Max content width: `1200px` (index), `860px` (about)
- Card grid: `repeat(auto-fill, minmax(280px, 1fr))` with `28px` gap

---

## Navigation Bar

Located below the header. Links:

| Label | Href | Notes |
|-------|------|-------|
| Home | `index.html` | Returns to landing page |
| About | `about.html` | Opens bio page |

---

## Cards — index.html

### Card 1 — Professional Page

| Property | Value |
|----------|-------|
| Class | `link-card card-portrait` |
| Link | `https://ar-portfolio-gray.vercel.app/` |
| Tag | Professional |
| Image | Processed headshot (warm vignette, dark bg) |
| Image style | Square `1/1`, image at `60%` width, top-aligned |
| Description | A seasoned professional with 15+ years of diverse experience, pursuing an international business degree and making a strategic transition into the corporate world. |
| Quote | "If you don't build your dream, someone else will hire you to help them build theirs." — Dhirubhai Ambani, Founder of Reliance Industries |
| Hover CTA | View Portfolio → |

---

### Card 2 — Star Trek Themed

| Property | Value |
|----------|-------|
| Class | `link-card card-logo` |
| Link | `https://startrek-theme-webpage.vercel.app/` |
| Tag | Sci-Fi |
| Image | Starfleet Command gold insignia on black |
| Image style | Square `1/1`, logo at `62%` width, centered with gold glow |
| Description | A seasoned officer with 15+ years of experience navigating uncharted sectors of the professional galaxy — now charting a bold new course through the cosmos of international business, ready to make first contact with the corporate frontier. |
| Quote | "Embracing change as essential for growth, prioritizing ethical leadership, the power of collaboration, and the relentless pursuit of knowledge to 'boldly go' beyond established limits." — Jean-Luc Picard |
| Hover CTA | Engage → |

---

### Card 3 — Harry Potter Themed

| Property | Value |
|----------|-------|
| Class | `link-card card-cover` |
| Link | `https://harry-potts-project.vercel.app/` |
| Tag | Wizarding World |
| Image | Sorting Hat in the Great Hall (warm vignette) |
| Image style | Square `1/1`, `object-fit: cover`, `object-position: center 65%` |
| Description | A seasoned practitioner of the arcane arts of business, with 15+ years conjuring results across diverse disciplines — now advancing through the hallowed halls of international commerce, wand in hand, to cast a defining spell on the corporate realm. |
| Quote | "Month after month, Wizard Academy equips people who want to make a difference…" — Roy H. Williams |
| Hover CTA | Enter the Great Hall → |

---

## CSS Card Classes

| Class | Aspect Ratio | Image Behaviour | Used By |
|-------|-------------|-----------------|---------|
| `.card-portrait` | `1/1` | 60% width, top-aligned, `object-fit: unset` | Card 1 |
| `.card-logo` | `1/1` | 62% width, centered, `object-fit: unset`, gold drop-shadow | Card 2 |
| `.card-cover` | `1/1` | Full cover, `object-position: center 65%` | Card 3 |

### Quote Block (`.card-quote`)

```css
.card-quote {
  margin-top: 14px;
  padding: 10px 12px;
  border-left: 2px solid var(--gold-dark);
  background: rgba(201,146,42,0.06);
  border-radius: 0 3px 3px 0;
}
.card-quote p {
  font-size: 0.78rem;
  font-style: italic;
  color: var(--text-muted);
  line-height: 1.6;
}
.card-quote .quote-attr {
  display: block;
  margin-top: 6px;
  font-size: 0.72rem;
  font-style: normal;
  letter-spacing: 0.1em;
  color: var(--gold-dark);
  text-transform: uppercase;
}
```

---

## About Page — about.html

| Element | Detail |
|---------|--------|
| Photo | Air Force official portrait, circular crop, gold border |
| Name | Alphaeus Russell |
| Tagline | Veteran · Business Student · Global Professional |
| Sections | Where It All Started / The Decision That Changed Everything / Continuing the Mission / Learning the Business of Trust / Where I Am Now / Who I Am When I'm Not Working |
| Source | `about-alphaeus-russell-article.md` |

---

## Adding a New Card

1. Choose a card class: `card-portrait`, `card-logo`, or `card-cover`
2. Base64-encode your image: `base64 -i image.jpg`
3. Copy an existing card block in `index.html` and update:
   - `href` — destination URL
   - `src` — base64 image data
   - `alt` — image description
   - `.card-tag` — category label
   - `.card-title` — card heading
   - `.card-desc` — short description
   - `.card-quote` — optional quote block
   - `.card-arrow` — hover CTA text

---

## Deployment

Since both files are fully self-contained, deploy by uploading `index.html` and `about.html` to any static host:

```bash
# Vercel
vercel deploy

# Netlify drag-and-drop
# Drop both files into netlify.com/drop

# GitHub Pages
git add index.html about.html index.md
git commit -m "portal update"
git push
```

> **Note:** Keep `index.html` and `about.html` in the **same directory** so the nav links (`href="about.html"`, `href="index.html"`) resolve correctly.

---

*Last updated: 2025 — My Portal*
