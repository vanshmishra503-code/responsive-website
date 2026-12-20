# Mobile-Friendly Website using CSS Media Queries

Task 4 – Web Development Internship (Elevate Labs).
A café landing page ("Brew & Bloom") built with a desktop layout and converted to a fully responsive, mobile-friendly design using CSS media queries.

## Files
| File | Purpose |
|------|---------|
| `index.html` | Page structure (includes the viewport meta tag) |
| `style.css`  | Desktop styles + responsive media queries |
| `images/`    | SVG images that scale inside their containers |

## What was done
1. Added `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
2. Used flexible units (`rem`, `%`, `fr`, `max-width`) instead of fixed pixel widths.
3. Made images fluid with `max-width: 100%; height: auto;`.
4. Wrote media queries for three breakpoints:

| Breakpoint | Changes |
|------------|---------|
| `max-width: 992px` (tablet) | Smaller headings, menu grid goes 4 → 2 columns |
| `max-width: 768px` (mobile) | Hero, columns and footer stack vertically, smaller fonts, form fields stack, nav collapses into a hamburger menu |
| `max-width: 480px` (small phone) | Menu grid becomes 1 column, tighter padding, full-width buttons |

5. Navigation collapses into a hamburger menu using a CSS-only checkbox toggle (no JavaScript).
6. Checked for horizontal overflow and scrolling issues.

## How to test
1. Open `index.html` in Chrome.
2. Press `F12`, then click the **device toolbar** icon (or `Ctrl+Shift+M`).
3. Try iPhone SE, iPhone 12 Pro, iPad and a custom width of 768px.

## Concepts used
Media queries, mobile/desktop-first design, viewport meta tag, flexbox, CSS grid, relative units (`%`, `rem`, `fr`), fluid images.

## Screenshots
See the `screenshots-task/` folder for desktop and mobile views.

## Author
Vansh Mishra
