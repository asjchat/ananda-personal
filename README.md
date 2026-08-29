# Ananda Chatterjee — E-Portfolio

Static site. No build step, no dependencies. Four pages sharing one stylesheet.

## Files
- `index.html` — About / landing page
- `research.html` — Research project
- `coursework.html` — Coursework, involvement, awards
- `cv.html` — CV with PDF download
- `styles.css` — shared styles for all pages
- `headshot.jpg` — portrait (1000×1250)
- `Ananda_Chatterjee_CV.pdf` — downloadable CV
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Publishing to GitHub Pages
1. Create a new **public** repository. Naming it `<your-username>.github.io` publishes at that address; any other name publishes at `<username>.github.io/<repo-name>/`.
2. Upload every file in this folder to the root of the repository — not inside a subfolder. `index.html` must sit at the top level.
3. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. Wait a minute or two, then open the URL GitHub shows on that page. Confirm it loads in a private browsing window — that verifies it is publicly accessible, which the program requires.

## Updating the CV
Replace `Ananda_Chatterjee_CV.pdf` with a new file of the same name. No HTML changes needed.

## Still to fill in
- Principal Investigator name on `research.html` (currently `[Dr. First Last]`)
