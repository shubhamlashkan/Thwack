# THWACK! — 30-Second Stress Smasher

A mobile-first, browser-based arcade game. This MVP runs as a static site; it does not require Supabase, a backend, accounts, or environment variables.

## What's included

- Pre-game target selection: The Micromanager, Monday 6:00 AM, 99% Loading, and Prod Bug Friday.
- Custom photo upload before the run starts (images up to 8 MB).
- Distinct illustrated artwork for each target choice.
- The selected target is shown in the game HUD and scorecard.
- Replay with the same target, or choose a different target after a run.
- Mobile-friendly touch controls, scorecard generation, and share flow.
- Developer credit: Developed by @shubhamlashkan.

## Deploy to Vercel

1. Extract this ZIP.
2. Upload the contents of the `THWACK-MVP` folder to a GitHub repository.
3. Import that repository in Vercel.
4. Use the default static deployment settings and deploy.

No build command, output directory, Supabase project, or environment variables are required. The Vercel URL can be shared directly.

## Local preview

Open `index.html` in a modern browser, or serve this folder with any static HTTP server.

## Notes

- Uploaded photos are processed locally in the browser and are not uploaded to a server.
- The game stores personal best and lifetime progress in browser local storage.
- Test on actual iOS Safari and Android Chrome before a broad public launch, especially photo selection and native image sharing.

## Social link preview

- `social-preview.png` is a 1200×630 preview image for link cards.
- Open Graph and Twitter Card metadata are included in `index.html`.
- The metadata currently contains `https://YOUR-VERCEL-PROJECT.vercel.app/social-preview.png` because the final Vercel hostname is not known yet. After deployment, replace `YOUR-VERCEL-PROJECT` in both `og:image` and `twitter:image` with the actual Vercel project hostname, then redeploy.
- After redeployment, use the social platform's link-preview debugger or allow time for its cache to refresh.
- The scorecard reuses the same vector target illustration drawn during gameplay; uploaded custom photos remain local to the browser.
