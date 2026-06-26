# Brendan Booth — Portfolio

A single self-contained `index.html` (all images are embedded, no other files needed). Drop it on GitHub Pages and you have a live portfolio site.

## Put it online with GitHub Pages

1. **Create a repo.** On GitHub, make a new public repository. For the cleanest URL, name it `your-username.github.io` (this gives you `https://your-username.github.io`). Any other name works too — it just gives a longer URL.
2. **Add the file.** Click **Add file → Upload files**, drag in `index.html`, and commit.
3. **Turn on Pages.** Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, pick the `main` branch and the `/ (root)` folder, then **Save**.
4. **Wait ~1 minute**, refresh the Pages settings, and your live link appears at the top. Share that.

To update the site later, just upload a new `index.html` over the old one.

## Editing

Everything lives in `index.html` — copy is in plain HTML near the bottom, colours and fonts are CSS variables at the top (`:root`). The hero step-response chart is an inline SVG. Images are base64 data URIs, so the file is ~0.85 MB and works offline.

## Custom domain (optional)

In **Settings → Pages → Custom domain**, add a domain you own (e.g. `brendanbooth.dev`) and point a CNAME record at `your-username.github.io` with your registrar.
