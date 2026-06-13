# Publish legal pages on GitHub Pages

RyeApp’s public Privacy Policy and Terms live in this `docs/` folder.

## Files

| File | Purpose |
|------|---------|
| `privacy.html` | **Use this URL in Google Play Console** |
| `terms.html` | Terms of Service (optional but recommended) |
| `index.html` | Simple landing page linking to both |
| `PRIVACY_POLICY.md` | Same policy, readable inside GitHub |
| `.nojekyll` | Tells GitHub not to run Jekyll on these files |

## Fix for Jekyll / `style.scss` build error

If you see an error like:

```
No such file or directory @ dir_chdir0 - /github/workspace/docs
assets/css/style.scss
```

**Cause:** GitHub tried to build `/docs` with Jekyll (default), but we only need plain HTML.

**Fix:** Use the included GitHub Actions workflow (static deploy, no Jekyll).

## One-time setup

### Step 1 — Push these files to GitHub

Upload or push:

- `docs/` (all files including `.nojekyll`)
- `.github/workflows/deploy-pages.yml`

```powershell
cd "C:\Users\BABY DRAGON\Projects\RyeApp"
git add docs/ .github/workflows/deploy-pages.yml
git commit -m "Add privacy policy and static GitHub Pages deploy"
git push
```

Or on GitHub: **Add file → Upload files** for `docs/` and the workflow file.

### Step 2 — Switch Pages to GitHub Actions

1. Open https://github.com/markadmin28/RyeApp → **Settings** → **Pages**
2. Under **Build and deployment** → **Source**, choose **GitHub Actions** (not “Deploy from a branch”)
3. Save if prompted

### Step 3 — Run the workflow

1. Go to **Actions** tab
2. Open **Deploy legal pages to GitHub Pages**
3. Click **Run workflow** (or wait for it to run automatically on push)
4. When it shows a green checkmark, the site is live

Site URL:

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

## Verify

Open the privacy URL in a browser (incognito is fine). Google Play must be able to load it without signing in.

## Custom domain (optional)

If you own `rye.app`, you can point a subdomain (e.g. `legal.rye.app`) to GitHub Pages in **Settings → Pages → Custom domain**.
