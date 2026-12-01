# Vikash Kumar Pandit — Portfolio

A responsive, accessible, single-page portfolio built with plain HTML, CSS, and JavaScript. It presents my background, selected projects, and the tools used across my public repositories.

## Run locally

No build step or dependencies are required. From the repository directory, run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Deploy to Vercel

1. Import `vikash-kumar-pandit/portfolio` from GitHub in Vercel.
2. Keep the framework preset set to **Other** and leave the build command and output directory empty.
3. Deploy. Vercel serves `index.html` from the repository root.

## Customize

- Update profile text and project descriptions in `index.html`.
- Adjust colors, typography, and layout in `styles.css`.
- Interactions (theme toggle, mobile navigation, project filters, and reading progress) are in `script.js`.
