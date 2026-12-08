# Wanderly Travel Agency – Lab 5 Capstone

**Theme:** Travel Agency Website
**Student:** Dev · BSc Data Science, KRMU

A fully responsive, static travel agency site built with only HTML5 and CSS3 (no JavaScript, no frameworks).

![Desktop screenshot](screenshot-desktop.png)
![Mobile screenshot](screenshot-mobile.png)

## Sections implemented
- **Header / Nav** – logo, brand name, internal links, "Skip to main content" link, CSS-only hamburger menu on mobile.
- **Hero banner** – full-width banner with title, tagline, CTA button and a slide-up keyframe animation.
- **Stats bar** – four highlight figures.
- **Tour packages** – four package cards (`<article>`) in a CSS Grid with hover effects.
- **Itinerary** – accordion built with `<details>`/`<summary>`, plus an `<aside>` listing what's included.
- **Reviews** – three traveller testimonials using `<blockquote>`.
- **Inquiry form** – labelled fields with `required`, placeholders, select, date and textarea.
- **Footer** – contact links, SVG social icons, copyright.

## Breakpoints and layout techniques
| Breakpoint | Behaviour |
|---|---|
| ≥ 1400px | Larger root font size |
| ≥ 1024px (desktop) | 4-column package grid, 3-column reviews |
| ≤ 1023px | 2-column grids |
| ≤ 768px (tablet) | Single-column grids, stacked header with hamburger menu, stacked form rows |
| ≤ 480px (mobile) | Smaller headings, stacked footer |

- **Flexbox:** header, nav, card footers, form rows, footer.
- **CSS Grid:** stats, package cards, reviews, itinerary layout.
- **CSS variables** in `:root` for colours, fonts and spacing; relative units (`rem`, `%`, `clamp()`).
- Google Fonts: Playfair Display and Poppins. Images are small SVGs in `images/`.
- Accessibility: semantic landmarks, alt text on all images, `aria-label`s, labelled form fields, focus styles, `prefers-reduced-motion`.

## How to open
**Locally:** download or clone the repo and open `index.html` in any browser.
**GitHub Pages (optional):** Settings → Pages → deploy from `main` / root. Link: _add your link here_.

## Files
`index.html`, `style.css`, `images/`, `README.md`, `screenshot-desktop.png`, `screenshot-mobile.png`
