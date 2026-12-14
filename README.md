# Calc

A phone calculator for a tag price against a stored per-gram rate. The page is black, the home-screen name is Calc, and the only result is one line at the bottom.

Open it from an `https://` address. iOS will not register the service worker on plain HTTP, except on `localhost`.

## GitHub Pages

1. Create a repository and push this folder as the repository root. `index.html`, `manifest.webmanifest`, and `sw.js` stay at the top level.
2. In the repository, open Settings, then Pages.
3. Deploy from the branch you pushed, folder `/` (root).
4. Wait until the site URL is `https://…github.io/…`.

If the site is a project URL with a subpath, the relative `./` paths in the manifest and service worker still match that folder.

## Cloudflare Pages

1. In Workers & Pages, create a Pages project and connect the same repository.
2. Leave the build command empty. Set the output directory to `/`.
3. Deploy. Use the `https://` URL Cloudflare gives the project.

## iPhone

1. Open the `https://` URL in Safari.
2. Share, then Add to Home Screen.
3. Open Calc from the home screen. It runs without the Safari address bar.

The first online visit stores the rate. After that the page opens with that rate when the phone has no signal. The ↻ control tries a new fetch. Tap the 24 figure to type a rate when both fetches fail. A later successful fetch replaces the typed rate.

The service worker caches the page shell only. Price requests are not stored in that cache. They are stored in `localStorage` on the page. After you change the page, bump the `calc-5` name in `sw.js` so an installed phone picks up the new shell.
