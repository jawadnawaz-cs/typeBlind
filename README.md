# TypeBlind Website (`com.jns.typeblind`)

Standalone static website ready to push directly to GitHub and deploy live on **Vercel**.

## Deploy to Vercel in 3 Steps

1. **Upload this folder to GitHub**
   - Create a new GitHub repository (e.g. `typeblind-site`).
   - Upload all files inside `typeblind-website-github` so `index.html`, `vercel.json`, `app-ads.txt`, `version.json`, `privacy.html`, `styles.css`, `logo.png`, and `downloads/` sit at the **root** of the repository.

2. **Deploy live on Vercel**
   - Open [vercel.com](https://vercel.com) → **Add New…** → **Project** → import your GitHub repository.
   - Use these exact settings:
     - **Framework Preset:** `Other`
     - **Root Directory:** `./`
     - **Build Command:** *(leave empty)*
     - **Output Directory:** `.`
   - Click **Deploy**.

3. **Copy your live Vercel URL**
   - Once Vercel gives you your live URL (for example `https://typeblind-site.vercel.app`), verify:
     - `https://YOUR-SITE.vercel.app/` loads cleanly
     - `https://YOUR-SITE.vercel.app/privacy.html` loads cleanly
     - `https://YOUR-SITE.vercel.app/app-ads.txt` shows `google.com, pub-4130283216813747, DIRECT, f08c47fec0942fa0`
     - `https://YOUR-SITE.vercel.app/version.json` returns valid JSON
   - Update `WEBSITE_URL`, `UPDATE_CONFIG_URL`, and `PRIVACY_POLICY_URL` in the Android project's `launch.properties` (and `directDownloadUrl` in `version.json`), then rebuild the final release `.apk`/`.aab` so the app checks your live Vercel URL.
