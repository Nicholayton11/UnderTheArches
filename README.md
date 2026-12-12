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

## Before going live

Anything highlighted in yellow on the page (class `todo` in `index.html`) is a placeholder for a fact still to fill in:

- [ ] Access hours
- [ ] Minimum term and notice period
- [ ] Container sizes (internal dimensions) and what each suits
- [ ] Prices
- [ ] Yard address and postcode (also add `streetAddress` and `postalCode` to the JSON-LD block in `index.html`)
- [ ] Map embed or a photo of the yard in the "Find us" section

When they are all filled in, delete the `.todo` and `.todo-box` rules from `styles.css`.

## Hosting

Any static host works. On GitHub Pages: Settings → Pages → deploy from the `main` branch, root folder. A custom domain can be added on the same page.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The page |
| `styles.css` | All styling |
| `images/buxton.jpg`, `images/buxton-1200.jpg` | Hero photo of Buxton, two sizes |
| `images/logo.png`, `images/logo-light.png` | Logo for light and dark backgrounds |
| `images/arch.png` | The arch mark on its own |
| `favicon.ico`, `images/apple-touch-icon.png` | Browser and home-screen icons |
| `fonts/archivo-latin.woff2`, `fonts/OFL.txt` | The Archivo font and its licence |
