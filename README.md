# Small&Simple website

Static website for Small&Simple Android apps.

## Pages

- `index.html` is the studio home and app catalog.
- `chromaflash.html` is the ChromaFlash product page.
- `elemental-td.html` is the Elemental TD game page.
- `privacy-policy.html` lists the published app policies.
- `privacy/` contains app-specific privacy pages.

## Add an app

1. Add a new app card in the `#apps` section of `index.html`. Copy the `.app-card` article and update its name, summary, tags, icon path, and detail-page link.
2. Create a root-level detail page (for example, `new-app.html`) using the structure and shared styles from `chromaflash.html`.
3. Put the app icon, screenshots, and optional demo videos in a folder under `assets/` (for example, `assets/new-app/`). Use relative paths from the page.
4. Add its privacy page to `privacy/` and link it from `privacy-policy.html`.
5. Update the home and detail page YouTube links when the app has a channel or playlist.

Shared site styling lives in `assets/site.css`; `assets/media.css` holds page-specific media and policy layouts, and `assets/mobile.css` applies shared small-screen refinements.
