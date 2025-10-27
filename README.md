# HCI - Travel Multipage Website

A simple static multipage website built for a Human-Computer Interaction (HCI) project. It showcases travel content with multiple pages, a responsive layout, and a small amount of client-side JavaScript for interactivity.

## Project structure

Root files:

- `index.html` — Home / landing page
- `about.html` — About the project / team
- `destinations.html` — Destinations list or information
- `gallery.html` — Image gallery
- `stories.html` — Travel stories or blog-like content
- `contact.html` — Contact form / information
- `wireframe.html` — Wireframe or design notes
- `styles.css` — Global stylesheet
- `script.js` — Client-side JavaScript
- `images/` — Folder containing site images

There is also a `package.json` in the root (optional scripts / metadata).

## Goals / features

- Static multi-page layout suitable for usability testing and demos.
- Clean, minimal CSS with a responsive layout.
- Simple JavaScript for small interactions / UI enhancements.

## How to preview locally

You can preview the site locally using a simple static file server. From the project root run one of the following:

Using Python 3 (recommended):

```bash
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

Or, if you prefer Node and have `http-server` installed:

```bash
npx http-server -p 8000
# then open http://localhost:8000
```

If `package.json` includes a preview script (check `npm run`), you can use that instead.

## Development notes

- Editing HTML/CSS/JS: files are plain static files — update and refresh the browser.
- Images live in `images/`. Add optimized images to avoid large page loads during testing.
- The site contains no backend. The contact page's form is static unless connected to a service.

## Deployment

This project can be hosted on any static host (GitHub Pages, Netlify, Vercel, Surge, etc.). For GitHub Pages, push the repo and enable Pages from the repository settings (select the `main` branch or `gh-pages` branch depending on your workflow).

## Contract (tiny)

- Inputs: Static HTML/CSS/JS and image assets in the project folder.
- Output: Static website served over HTTP.
- Error modes: Missing images will 404; contact page is not functional unless wired to a backend.

## Quick checklist / edge cases

- Empty images/ large images — optimize for size.
- Mobile / narrow screens — check responsiveness in `styles.css`.
- Broken links — verify pages reference correct filenames.

## Contributing

1. Fork and branch.
2. Make small, focused changes.
3. Test by running a local static server and check the pages.
4. Open a pull request with a description of your changes.

## License & credits

Add a license file if you intend to publish this code. If you want a quick default, consider MIT or CC-BY for content.

---

If you'd like, I can also:

- Add a screenshot or demo GIF to the README.
- Add a small `preview` script to `package.json`.
- Run a quick link/file check to validate the README entries.

If you want any of those, tell me which and I'll add them next.
