# mattopasqua.github.io

Personal academic website for **Martino Pasqualotto**, hosted via GitHub Pages at [https://mattopasqua.github.io](https://mattopasqua.github.io).

Built with plain static HTML, CSS, and a minimal inline `<script>` for the figure zoom dialog (no build step or Jekyll required).

## Structure

```text
.
├── .nojekyll
├── index.html
├── style.css
└── assets/
    ├── favicon.svg
    └── figures/
        ├── ecoli_ensemble_equivalence.png
        ├── kalman_tracking.png
        └── network_influencers_communities.png
```

## Updating Later

### 1. Add your CV (PDF)
1. Upload your PDF to `assets/cv.pdf` (via `git push` or GitHub's *Add file → Upload files*).
2. In `index.html`, remove the `CV (PDF · coming soon)` `<span>` and uncomment the `<a class="pill-link" href="assets/cv.pdf" ...>` block directly above it.

### 2. Add your Master's Thesis figure & link
1. Upload the key figure to `assets/figures/thesis.png`.
2. In `index.html` inside the `#thesis` card:
   - Replace the `<svg class="schematic-svg">...</svg>` placeholder with the commented `<button class="figure-button" ...><img ... src="assets/figures/thesis.png" ...></button>` block right above it.
   - Update the `<figcaption>` text.
   - Optionally replace `Code & manuscript forthcoming` with the commented link in `.card-footer`.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.
