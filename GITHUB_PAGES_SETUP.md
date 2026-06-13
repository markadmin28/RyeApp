# Publish legal pages on GitHub Pages

RyeApp’s public Privacy Policy and Terms live in this `docs/` folder.

## Files

| File | Purpose |
|------|---------|
| `privacy.html` | **Use this URL in Google Play Console** |
| `terms.html` | Terms of Service (optional but recommended) |
| `index.html` | Simple landing page linking to both |
| `PRIVACY_POLICY.md` | Same policy, readable inside GitHub |

## One-time setup

1. Push this repo to GitHub (if not already).
2. On GitHub, open your repo → **Settings** → **Pages**.
3. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` (or `master`)
   - **Folder:** `/docs`
4. Click **Save**.
5. Wait 1–3 minutes. Your site URL will be:
   ```
   https://markadmin28.github.io/RyeApp/
   ```

## URLs for Google Play

| Field | URL |
|-------|-----|
| **Privacy policy** | **https://markadmin28.github.io/RyeApp/privacy.html** |
| **Terms (if asked)** | https://markadmin28.github.io/RyeApp/terms.html |
| **Legal home** | https://markadmin28.github.io/RyeApp/ |

Repo: https://github.com/markadmin28/RyeApp

## Push to GitHub

From your project folder:

```powershell
cd "C:\Users\BABY DRAGON\Projects\RyeApp"
git add docs/
git commit -m "Add privacy policy and terms for GitHub Pages"
git push
```

If `git` is not installed, you can also upload the `docs/` folder through the GitHub website (**Add file → Upload files**).

## Verify

Open the privacy URL in a browser (incognito is fine). Google Play must be able to load it without signing in.

## Custom domain (optional)

If you own `rye.app`, you can point a subdomain (e.g. `legal.rye.app`) to GitHub Pages later in repo **Settings → Pages → Custom domain**.
