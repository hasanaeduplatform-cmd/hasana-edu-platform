# Hasana Edu Platform — PWA (GitHub Pages)

## GitHub Pages deployment
1. Create a GitHub repository (for example `hasana-edu-platform`).
2. Upload **all contents** of this folder to the repository root (not the containing folder).
3. Open **Settings → Pages**. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish, then open the published HTTPS URL in Chrome.
5. In Chrome use **⋮ → Install app** (or **Add to Home screen**).

## Files
- `index.html`: original `l2_index.html`, renamed for GitHub Pages; PWA metadata added.
- `manifest.json`: app identity, display mode and icons.
- `sw.js`: app-shell/offline fallback and static asset caching. Firebase/auth/payment/API traffic is intentionally not cached by this service worker.
- `hasana-edu-splash.jpg`: supplied splash artwork.
- `icons/`: supplied app mark exported to standard icon sizes.

## Important notes
- GitHub Pages requires HTTPS for service workers and PWA installation.
- Keep the files in the repository root so the relative paths and service-worker scope work.
- The first online visit is required to cache the app shell. Dynamic Firebase content still requires a working connection unless the existing Firebase SDK/local persistence supports that particular data offline.
- If you later change app files, increment `CACHE_VERSION` in `sw.js` (for example `v2`) to refresh the shell cache.
