# BelaDCasa — GitHub Pages Deployment

This folder is ready to deploy as-is. `index.html` is at the root and all photos are in `/images`.

## Easiest way (no command line, ~3 minutes)

1. Go to https://github.com and sign in (or create a free account).
2. Click the **+** icon (top right) → **New repository**.
   - Name it anything, e.g. `belladcasa`
   - Set it to **Public**
   - Do NOT add a README (you already have one)
   - Click **Create repository**
3. On the new repo page, click **"uploading an existing file"**.
4. Drag in **everything from this folder** — `index.html`, the `README.md`, and the whole `images` folder — then click **Commit changes**.
5. Go to the repo's **Settings** tab → **Pages** (left sidebar).
6. Under "Build and deployment", set **Source** to `Deploy from a branch`, Branch: `main`, Folder: `/ (root)` → **Save**.
7. Wait about 1 minute, then refresh — GitHub will show your live URL:
   `https://<your-username>.github.io/<repo-name>/`

That's your permanent, free website. Any time you want to update a photo or text, open the file on GitHub, click the pencil (edit) icon, make the change, and commit — it redeploys automatically in under a minute.

## Still to do
- Replace the "Book on Airbnb" button link (search `href="#"` near `id="booklink"` in `index.html`) with your real Airbnb listing URL.
- Optional: add a custom domain under Settings → Pages → Custom domain, if you own one.
