# Cheffy App Landing Page

This repository contains the landing page for the Cheffy app, a meal planning and recipe discovery application.

## Website

The landing page is hosted at [cheffyapp.recipes](https://cheffyapp.recipes).

## Project Structure

- `index.html` - Main landing page
- `privacy-policy.html` - Privacy policy page
- `css/` - Stylesheet directory
  - `styles.css` - Main stylesheet
- `js/` - JavaScript directory
  - `main.js` - Interactive features
- `images/` - Image assets
  - `icons/` - App icons and favicon
  - `screenshots/` - App screenshots
- `CNAME` - Custom domain configuration for GitHub Pages

## Development

This site is built with vanilla HTML, CSS, and JavaScript, and is hosted on GitHub Pages.

### Local Development

To run this site locally:

1. Clone the repository
2. Open `index.html` in your browser

### Deployment

The site is automatically deployed to GitHub Pages when changes are pushed to the main branch.

## Custom Domain Setup

This site uses a custom domain (cheffyapp.recipes) configured through GitHub Pages:

1. CNAME file in the repository root
2. DNS configuration with the domain registrar:
   - A records pointing to GitHub Pages IP addresses
   - CNAME record for www subdomain

## Links that open the app

`/open/*` (production), `/staging/open/*` and `/dev/open/*` are the app's universal links: the Cheffy apps claim them
(`.well-known/apple-app-site-association` for iOS, `.well-known/assetlinks.json` for Android) and open
`/open/recipe/123` on their own `/recipe/123` screen. A phone without the app lands on `open/index.html` (or, for a
deeper path, `404.html`, which GitHub Pages serves for any missing path and which shows the same page under `/open/`),
which points to the stores. Sign-in's `/login-callback` is a separate path and stays as it is. GitHub Pages answers a deeper path with HTTP 404, so link previews and link checkers see a 404 for
`/open/recipe/123` (a visitor in a browser sees the right page). `open/index.html`, `staging/open/index.html`,
`dev/open/index.html` and `404.html` carry the same copy: change them together. A new path under
`/open/` needs no change here, only in the app (`src/lib/links/open.ts` in cheffy-rn).

## Beta Testing

Beta testing materials are stored in the `beta-testers` folder (not included in the repository).

## License

All rights reserved. The content and design of this website are proprietary to Cheffy.
