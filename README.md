# THWACK! MVP (static web build)

This build intentionally has no backend, leaderboard, accounts, or challenge-link service.

## Deploy to Vercel
1. Create a GitHub repository.
2. Upload `index.html` to the repository root.
3. In Vercel, choose **Add New → Project** and import that repository.
4. Keep the framework preset as **Other** and leave build/output settings at their defaults (no build command required).
5. Deploy. Vercel will provide a `*.vercel.app` URL.

## Included changes
- More compact layouts for narrow and short mobile screens.
- Safe-area-aware, scrollable end-of-run panel and larger touch targets.
- One-tap sharing copies the caption and starts a scorecard PNG download.
- Opens the native share sheet with the scorecard image, caption, and game URL where supported.
- Fallback keeps the caption copied and image download available when native sharing is unsupported.
- Share caption includes score, rank, combo, target, live game URL, and developer credit.
- Developer credit appears on the home screen and scorecard image.

The share link uses the deployed page's current URL automatically. No domain or environment variables are needed.


Note: Browsers control where downloaded files are stored. A website cannot silently save an image directly into a phone Photos/Gallery library on every platform; on some devices the user may need to confirm the download or save the image from the browser.
