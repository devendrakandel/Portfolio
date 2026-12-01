# Devendra Kandel — Portfolio

A simple, responsive personal portfolio for a web and software development student. Built with plain HTML, CSS and JavaScript — no build tools or frameworks required.

**Live site:** <https://devendrakandel.github.io/Portfolio/>

---

## What's included

- **Responsive layout** that works on desktop, tablet and mobile
- **Accessible navigation** with a keyboard-friendly hamburger menu on small screens
- **Sections:** hero, about, projects, skills and contact
- **Project cards** with technology tags and source-code links
- **SEO basics:** meta description, Open Graph tags, canonical URL and SVG favicon
- **Skip link and visible focus states** for screen-reader and keyboard users
- **Zero dependencies** — just open `index.html` in a browser

---

## Projects

- **FrostWear — Winter Storefront** — a responsive, multi-page winter-clothing storefront built with HTML, CSS, JavaScript and JSON product data. Includes product search, a cart drawer with quantity controls, a wishlist and `localStorage` persistence.
  - Code: <https://github.com/hyperbiraj12345-code/FrostWear>
  - Demo: <https://hyperbiraj12345-code.github.io/FrostWear/Pages/Home/index.html>

The remaining two cards in `index.html` are placeholders.

---

## Project structure

```text
portfolio/
├── index.html      # Page structure and content
├── style.css       # Layout, colours and responsive rules
├── javascript.js   # Mobile menu toggle and dynamic footer year
├── favicon.svg     # Browser tab icon
├── robots.txt      # Search-engine crawler rules
├── sitemap.xml     # Search-engine sitemap
└── README.md       # This file
```

---

## Run it locally

No installation is needed.

**Option 1 — open the file directly**

Double-click `index.html`, or:

```powershell
Start-Process "J:\portfolio\index.html"
```

**Option 2 — serve it with Python (recommended for testing)**

```powershell
cd J:\portfolio
python -m http.server 8000
```

Then visit <http://localhost:8000>.

---

## Before you publish or share this

The site currently contains a few **intentional placeholders**. Replace these first:

1. **Projects** — card 01 (FrostWear) is done. Replace cards 02 and 03 in `index.html` under `<!-- Projects -->`.
   For each project, add:
   - a real title and 1–2 sentence description
   - the technologies you used
   - a link to the repository
   - a live demo link if you have one
2. **Email address** — confirm the address in the Contact section. The visible text and the `mailto:` link must match.
3. **Social links** — double-check the GitHub and LinkedIn URLs.
4. **Hero stats** — update the project/language counts if they change.
5. **Photo (optional)** — replace the `DK` initials with a real image if you want a more personal feel.
6. **Page title and description** — update the `<title>` and meta description in `<head>` if your focus changes.

Search for `TODO` in `index.html` to find the placeholders quickly.

---

## Customising

### Colours and spacing

All design tokens are at the top of `style.css` under `:root`:

```css
:root {
  --accent: #e70051;
  --ink: #22252b;
  --muted: #555b66;
  --line: #e6e6ea;
  --surface: #ffffff;
  --soft: #f7f7f9;
}
```

Change `--accent` to re-theme buttons, links, headings and icons in one place.

### Adding a project

Copy an existing `<article class="project-card">` block inside `.projects-grid` and edit its content. The grid automatically handles 1, 2 or 3+ columns.

### Changing the mobile breakpoint

The menu switches to a hamburger at `760px` in `javascript.js` and in the `@media (max-width: 760px)` rule in `style.css`. Keep both values in sync.

---

## Deploying with GitHub Pages

This repository is already set up for GitHub Pages.

1. Commit your changes:
   ```powershell
   cd J:\portfolio
   git add .
   git commit -m "Update portfolio content"
   git push origin main
   ```
2. In GitHub, go to **Settings → Pages**.
3. Set **Source** to `Deploy from a branch`, then choose `main` / `/ (root)`.
4. Save. Your site will be available at <https://devendrakandel.github.io/Portfolio/> within a minute or two.

If you later buy a custom domain, add a `CNAME` file at the repository root and update the `canonical` and `og:url` values in `index.html`.

---

## Notes

- The JavaScript only handles the mobile menu and footer year. If JavaScript is disabled, the desktop layout and all content still work.
- External links use `rel="noopener noreferrer"` for safer tab opening.
- The site is intentionally lightweight: no images, fonts or libraries are loaded over the network.

---

## License

Personal portfolio — use it as a reference, but please write your own content and don't copy someone else's projects or personal details.
