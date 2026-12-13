# Under the Arches Storage

Website for Under the Arches Storage, container storage in Buxton, Derbyshire.

It is one static page: `index.html` and `styles.css`, plus the images in `images/`. There is no build step and nothing to install.

## Run it locally

Open `index.html` in a browser, or serve the folder so links behave as they will online:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Change the look

Colours and spacing are CSS variables at the top of `styles.css`. To re-colour the page, change `--accent` (it's brass, `#c9a55c`; steel blue `#8fb0cf` and sage green `#a5b98f` were the other options).

The font is Archivo, stored in `fonts/` so the page doesn't load anything from Google. It's free to use under the SIL Open Font License (`fonts/OFL.txt`).

## Editing the content

All the wording is in `index.html`. Prices aren't shown on purpose: they're on request.

The container drawings in the Sizes section are inline SVGs drawn to scale, with the measurements as text placed over them. To change a measurement, edit the text in the matching `<p class="dim ...">`; the drawing itself only needs redrawing if a container's proportions change.

If you want the yard's address on the page later, also add `streetAddress` and `postalCode` to the JSON-LD block at the top of `index.html`, which is what Google reads for local listings. Opening hours are already in it (`openingHours`); keep them in step with the Access card.

## Hosting

The site is published with GitHub Pages from the root of the `main` branch (Settings → Pages → Deploy from a branch → `main`, `/ (root)`). Every push to `main` updates the live site within a minute or two.

- `CNAME` holds the domain, underthearchesstorage.co.uk. Keep it: without it GitHub Pages drops the custom domain.
- `.nojekyll` tells GitHub Pages to serve the files exactly as they are, with no Jekyll build.

The site's address, https://underthearchesstorage.co.uk/, is written into `index.html` (canonical link, sharing tags and the JSON-LD block), `robots.txt` and `sitemap.xml`. If the address ever changes, update all three. Once it's live, add the site to Google Search Console and Bing Webmaster Tools and submit `sitemap.xml`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The page |
| `404.html` | Shown for any address that doesn't exist (GitHub Pages uses it automatically) |
| `styles.css` | All styling |
| `images/buxton.jpg`, `images/buxton-1200.jpg` | Hero photo of Buxton, two sizes |
| `images/logo.png`, `images/logo-light.png`, `images/logo-light@2x.png` | Logo for light and dark backgrounds (the @2x copy keeps the big header logo sharp on high-resolution screens) |
| `images/arch.png` | The arch mark on its own |
| `favicon.ico`, `images/apple-touch-icon.png` | Browser and home-screen icons |
| `fonts/archivo-latin.woff2`, `fonts/OFL.txt` | The Archivo font and its licence |
| `robots.txt`, `sitemap.xml` | Tell search engines what to crawl and where the page is |
| `CNAME`, `.nojekyll` | GitHub Pages settings: the domain, and no Jekyll build |
