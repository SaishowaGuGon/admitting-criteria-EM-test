ED Disposition CDS — Ready-to-Drop PWA Bundle
==============================================
Decision-support prototype only (NO PHI). Includes 14 acute ED pathways
plus alternative Alcohol Withdrawal scales (CIWA-Ar, mMINDS, BAWS, RASS).

3-Step Deployment & Mobile Install:
1. Unzip this folder (`ed_disposition_cds_pwa.zip`) onto your computer.
2. Host for a live HTTPS link (required for mobile install & offline sync):
   - Netlify Drop: Drag the unzipped folder onto https://app.netlify.com/drop
   - OR GitHub Pages: Upload all files in this folder to a repo and enable Pages.
   (Tip: Editing `diagnoses.json` on your host updates pathways automatically
   without touching `index.html`.)
3. Install to your phone's Home Screen:
   - iPhone / iPad (Safari): Open your HTTPS link -> Share icon -> Add to Home Screen.
   - Android (Chrome): Open your HTTPS link -> Menu (3 dots) -> Install app.

Files Included:
- index.html      Main single-page app (works offline + embedded fallback)
- diagnoses.json  Standalone 14-pathway schema (with altScales on etoh)
- manifest.json   Web app manifest for standalone home-screen launch
- sw.js           Service worker (network-first JSON, cache-first shell/icons)
- icon-192.png    Home screen app icon (192x192)
- icon-512.png    Splash / high-res app icon (512x512)
