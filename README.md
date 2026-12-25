# NeuralDackel research website

A responsive, single-page academic research site for Matthew Nishimoto, built with plain HTML, CSS, and JavaScript for GitHub Pages.

## Files

- `index.html` — page structure and content
- `assets/css/styles.css` — responsive visual design and animations
- `assets/js/main.js` — mobile navigation, scroll progress, and reveal effects
- `assets/img/favicon.svg` — NeuralDackel favicon
- `.nojekyll` — tells GitHub Pages to serve the static files as-is

## Publish with GitHub Pages

1. Open the repository: https://github.com/neuralDackel/neuraldackel.github.io
2. Choose **Add file → Upload files**.
3. Upload the contents of this folder, keeping the directory structure intact. `index.html` must be in the repository root, not inside an extra `neuraldackel-site` folder.
4. Commit the files to the `main` branch.
5. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
6. After GitHub finishes deploying, visit https://neuraldackel.github.io.

## Personalize before public launch

Search the source for `TO BE ADDED` and `link to be added` and update the following:

- Add your academic email address in the contact section and make the text a `mailto:` link.
- Add your current CV as a PDF under `assets/` and link it from the CV resource panel.
- Add verified publication/preprint citations and links when ready. Do not label manuscripts as published unless they are published.
- Add your LinkedIn, Google Scholar, ORCID, and other professional links if you want them included.
- Confirm the affiliation wording and research descriptions match how you want to present your work publicly.

## Local preview

You can open `index.html` directly in a browser. For a local server, run from this folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Notes

- No framework, build step, backend, or paid hosting is required.
- The visualizations are original inline SVG/CSS artwork, not fabricated experimental data.
- The page respects the visitor's reduced-motion accessibility preference.
