# Hello Space

A tiny, single-file responsive HTML page that says "Hello Space" with a subtle animated starfield. Built with Tailwind CSS via CDN, the page is lightweight, accessible, and production-ready for use as a minimal landing snippet or demo.

## Features

- Single-file HTML app (index.html) — open in any browser
- Uses Tailwind CSS CDN for modern, responsive styling
- Subtle animated starfield background drawn on a canvas
- Fully responsive typography and layout
- Respects prefers-reduced-motion for accessibility
- Lightweight, accessible, and easy to customize

## Usage

1. Download or clone the files in this repo.
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).

No build step or server is required — the page runs entirely in the browser.

## Customization

- To change the displayed text, edit the H1 element with id `greeting` in `index.html`.
- Adjust star density by modifying `STAR_COUNT_RATIO` in the inline script.
- Tailwind utilities are available via the CDN; to extend the theme, edit the small `tailwind.config` object at the top of the page.

## Accessibility

- The app respects `prefers-reduced-motion` and will stop animation if the user prefers reduced motion.
- Semantic HTML and ARIA attributes are provided for screen readers.

## License

This project is licensed under the MIT License — see the LICENSE file for details.
