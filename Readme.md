# Landing Page

A responsive landing page built with HTML and CSS, based on [The Odin Project](https://www.theodinproject.com/) landing page assignment.

## Overview

Single-page layout with a header, hero, information section, quote, call-to-action, and footer. The design follows the provided style guide for colors and typography, with a mobile-first responsive layout.

## Features

- **Responsive layout** — mobile, tablet (640px+), and desktop (900px+)
- **Burger menu** — collapsible navigation on mobile and tablet
- **CSS custom properties** — colors and typography defined in `:root`
- **Accessible navigation** — burger button uses `aria-expanded`, `aria-controls`, and `aria-label`

## Tech Stack

- HTML5
- CSS3 (Flexbox & Grid)
- Vanilla JavaScript (burger menu toggle)
- [Roboto](https://fonts.google.com/specimen/Roboto) via Google Fonts

## Project Structure

```
project-landing-page/
├── index.html          # Page markup
├── style.css           # Styles and responsive breakpoints
├── img/                # Logo and hero image
├── colors-and-fonts.png # Color & typography reference
├── full-design.png     # Full layout reference
└── Readme.mdn
```

## Getting Started

No build step or dependencies required.

1. Clone or download the repository
2. Open `index.html` in your browser

Or serve locally with any static file server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Design Reference

### Colors

| Usage | Hex |
|-------|-----|
| Dark background (header, hero, footer) | `#1F2937` |
| Hero main text | `#F9FAF8` |
| Hero secondary text & header links | `#E5E7EB` |
| Primary / buttons / CTA | `#3882F6` |
| Dark text (info, quote) | `#1F2937` |
| Quote background | `#E5E7EB` |

### Typography

| Element | Size | Weight |
|---------|------|--------|
| Hero heading | 48px | 900 |
| Hero subtext & links | 18px | — |
| Hero logo | 24px | — |
| Info heading | 36px | 900 |
| Quote text | 36px | 300 (italic) |

## Breakpoints

| Breakpoint | Layout changes |
|------------|----------------|
| Default | Single column, burger menu |
| `640px` | 2-column info grid, increased section padding |
| `900px` | Side-by-side hero, 4-column info grid, horizontal nav |

## Sections

1. **Header** — logo and navigation (burger menu below 900px)
2. **Hero** — headline, subtext, sign-up button, and image
3. **Info** — four bordered placeholder boxes with subtext
4. **Quote** — italic testimonial with attribution
5. **Call to action** — blue card on white background
6. **Footer** — copyright notice

## License

Educational project. Design reference from The Odin Project.
