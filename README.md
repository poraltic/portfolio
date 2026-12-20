# Estevan Mora · Portfolio

**Live site: https://poraltic.github.io/portfolio/**

Source for my personal portfolio site: a single, dependency-free page that presents my experience, projects, skills and contact links as a full-stack software engineer (React, Java, Spring Boot, Node.js, AWS).

## Highlights

- **No framework, no build step.** One `index.html` with hand-written HTML, CSS and a small amount of vanilla JavaScript.
- **Animated stack diagram.** The hero shows a request travelling from browser to API to events to data, built with CSS Grid, inline SVG icons and a keyframe animation. On phones it reflows into a vertical layout.
- **Data-driven sections.** Experience and skills are rendered from plain JavaScript arrays, so updating the resume means editing data, not markup.
- **Responsive and accessible.** Fluid type with `clamp()`, breakpoints at 860px and 640px, semantic landmarks, ARIA labels on diagrams, visible focus outlines, 44px touch targets and `prefers-reduced-motion` support.
- **Light and dark mode.** Colours are CSS custom properties using `light-dark()`, so the page follows the visitor's system theme.
- **Link previews.** Open Graph and Twitter card tags plus a 1200×630 `og-image.png`, so sharing the URL on LinkedIn, Slack or iMessage shows a proper card. An inline SVG favicon and `theme-color` match the palette.
- **Copy-to-clipboard contact links** using the async Clipboard API, with a fallback message.

## Deployment

Hosted on GitHub Pages straight from the `main` branch root. Every push to `main` redeploys the site.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Checks

Every pull request runs `.github/workflows/checks.yml`:

- **Validate HTML** with [html-validate](https://html-validate.org) (rules in `.htmlvalidate.json`)
- **Check links** in the pages and this README with [lychee](https://lychee.cli.rs), so a broken project or contact link is caught before it goes live

Run the HTML check locally with `npx html-validate "*.html"`.

## Featured project

[Destiny Comp Tracker](https://github.com/poraltic/DestinyCompTracker): a React 19 + Vite app on the Bungie API that shows a Destiny 2 player's recent competitive matches and every player's rank. [Live site](https://poraltic.github.io/DestinyCompTracker/).

## Contact

- Email: [estevanmora90@gmail.com](mailto:estevanmora90@gmail.com)
- LinkedIn: [in/estevan-mora-55784b218](https://www.linkedin.com/in/estevan-mora-55784b218)
- GitHub: [@poraltic](https://github.com/poraltic)
