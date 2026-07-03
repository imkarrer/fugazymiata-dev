# fugazymiata-dev

Static site for TikTok / Meta developer portal URLs (Terms, Privacy, app website).

## GitHub Pages

1. Create a new repo on GitHub named `fugazymiata-dev` (public).
2. Push this folder:

```powershell
cd C:\Users\isaac\fugazymiata-dev
git remote add origin https://github.com/YOUR_USERNAME/fugazymiata-dev.git
git push -u origin main
```

3. On GitHub: **Settings → Pages → Build from branch → `main` / `/ (root)` → Save**.

Your URLs (replace `YOUR_USERNAME`):

| Page | URL |
|------|-----|
| Website | `https://YOUR_USERNAME.github.io/fugazymiata-dev/` |
| Terms | `https://YOUR_USERNAME.github.io/fugazymiata-dev/terms.html` |
| Privacy | `https://YOUR_USERNAME.github.io/fugazymiata-dev/privacy.html` |

## TikTok URL verification

In the TikTok developer portal → **URL properties**:

- Verify by **URL prefix** `https://YOUR_USERNAME.github.io/fugazymiata-dev/`
- Download TikTok's signature file and commit it to this repo root, then push again

Use the Terms and Privacy URLs above in your TikTok app configuration.
