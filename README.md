# My Portfolio — Week 2: CSS Mastery

A responsive, accessible portfolio site built with semantic HTML and mobile-first CSS. The project demonstrates the CSS box model, a reusable typography and color system, Flexbox navigation and footer layouts, responsive Grid cards, responsive forms, and interaction states.

## Pages

- `index.html` — portfolio home page and selected work
- `about.html` — profile and working principles
- `projects.html` — responsive project card grid (one column on mobile, two on tablet, three on desktop)
- `contact.html` — responsive contact form with validation and contact sidebar
- `box-model-practice.html` — content, padding, border, margin, box sizing, and exact-width card exercises
- `semantic-html-accessibility.html` — Week 1 technical article on semantic HTML and accessibility
- `styles.css` — shared responsive design system

## Run locally

No build tools are required. Open `index.html` in a browser, or serve the folder with any static web server. Google Fonts and sample photography load from external services; the pages remain usable if those services are unavailable.

## Customize

Replace the sample name, bio, project descriptions, email address, social links, and image URLs with your own. Update the page titles and descriptions as well. The theme colors and type scale are defined as CSS custom properties at the top of `styles.css`.

## Responsive and accessibility notes

The layout is mobile-first and includes tablet and desktop breakpoints at 768px, 1024px, and 1280px. Navigation uses a CSS-only checkbox toggle on smaller screens and a horizontal Flexbox menu on desktop. Pages include skip links, landmarks, descriptive image alternatives, visible focus styles, and reduced-motion support. Test at 320px, 768px, 1024px, and 1440px, and verify keyboard navigation in a browser.

## Week 2 practice checklist

- [x] Shared stylesheet and base reset
- [x] Typography scale and font pairing
- [x] Color palette with CSS custom properties
- [x] Responsive navigation and multi-column footer
- [x] Responsive project cards and contact form
- [x] Button variants, hover states, focus states, and transitions
- [x] Box model practice page
- [x] Week 1 semantic HTML and accessibility article
- [ ] Complete Flexbox Froggy and Grid Garden exercises
- [ ] Manually test at the required viewport widths and on a mobile device
