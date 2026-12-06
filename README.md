# Learnly - Online Learning Platform

**Course:** Web Dev I | **Lab Assignment 5 - Capstone: Responsive Website Project**
**Theme:** Online Learning Platform

## Description
A responsive, single-page landing site built with only HTML5 and CSS3 (no JavaScript).

### Sections implemented
- Header with logo, navigation, "Skip to main content" link and a CSS-only mobile menu
- Hero banner with headline, tagline, call-to-action buttons and a keyframe entrance animation
- Course cards (CSS Grid) with a visual-only category filter bar
- "How it works" ordered list with a student-offer `<aside>`
- Testimonials using `<figure>`, `<blockquote>` and `<figcaption>`
- Pricing plans (Free, Pro, Team)
- FAQ accordion using `<details>` and `<summary>`
- Contact / sign-up form with labels, placeholders and `required` fields
- Footer with links, SVG social icons and copyright

## Layout techniques
- **Flexbox:** header, navigation, hero, filter chips, footer
- **CSS Grid:** course cards, testimonials, pricing, two-column sections
- **CSS variables** in `:root` for colours, fonts, spacing; relative units (`rem`, `%`, `clamp()`)

## Breakpoints
| Width | Behaviour |
|-------|-----------|
| >= 1400px | Larger root font and wider container |
| <= 1024px | Course and testimonial grids become 2 columns |
| <= 768px | All grids single column, header items stacked with a toggle menu |
| <= 480px | Full-width buttons, tighter spacing |

## Accessibility
Semantic landmarks, meaningful `alt` text, `aria-label` on the menu toggle and navs, labelled form fields, visible focus styles, reduced-motion support.

## How to run
1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Optional GitHub Pages link: _add your link here_

## Folder structure
```
index.html
style.css
README.md
images/
screenshot-desktop.png   (add yours)
screenshot-mobile.png    (add yours)
```
