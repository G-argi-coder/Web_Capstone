# FASHIONISTA — Curated Contemporary Apparel Store

A responsive, editorial-style fashion e-commerce storefront built using semantic HTML5 and modern CSS3.

## Project Overview
**FASHIONISTA** showcases a contemporary apparel and accessories catalog designed with a warm ivory, espresso, and bronze aesthetic. The page features a full-bleed seasonal campaign banner, department showcase cards, a filterable product catalog, client testimonials, and a newsletter signup section.

## Folder Structure
```text
Capstone_WEBDEV/
├── index.html
├── style.css
├── Images/
└── README.md
```

## Layout Techniques Used
* **CSS Flexbox:** Used for the sticky top navigation bar, search input alignment, category card captions, client reviewer rows, and newsletter subscription form.
* **CSS Grid:** Used for the main shop layout (`sidebar + product catalog`), 3-column department cards, 3-column product listing grid, 3-column client testimonials, and 4-column footer.
* **CSS Custom Properties (`:root`):** Centralized color palette (`--bg-ivory`, `--ink-espresso`, `--accent-bronze`), font families (`Cormorant Garamond` & `Plus Jakarta Sans`), and smooth hover transitions.
* **Accessibility & Semantics:** Built with semantic tags (`<header>`, `<nav>`, `<main>`, `<aside>`, `<section>`, `<article>`, `<footer>`), skip-to-content navigation, form `<label>` associations, and descriptive `alt` text.

## Responsive Breakpoints
* **Desktop (`> 1024px`):** Multi-column grids (`3 columns` for products/categories) with a fixed `240px` filter sidebar.
* **Tablet (`<= 1024px`):** Compacts the sidebar (`210px`) and adjusts the product catalog to a `2-column` grid.
* **Small Tablet / Mobile (`<= 768px`):** Stacks the header navigation vertically and collapses the sidebar, department cards, product grid, testimonials, and footer into a single-column layout.
* **Mobile (`<= 480px`):** Scales down display headings and stacks the newsletter input and button vertically.