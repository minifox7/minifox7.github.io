# Min2Fox Wallpapers — draft storefront

Static, single-page catalog for 코모스님's digital products (English, global audience). Final upload copy for https://minifox7.github.io/ (user-site repo `minifox7.github.io`).

Brand on this site: **Min2Fox Wallpapers** (existing Pinterest business name). Zedge shop name: **Luma Wallpaper Studio** (`LumaWallpaperStudio`).

## What is in this folder

| File | Purpose |
| --- | --- |
| `index.html` | Catalog (shop, previews, Zedge, coming soon) |
| `privacy.html` | Short privacy note |
| `404.html` | GitHub Pages not-found page |
| `.nojekyll` | Lets GitHub Pages serve files as-is |
| `robots.txt` | Disallow all while this is a draft |
| `assets/css/styles.css` | Styles (no external fonts or scripts) |
| `assets/images/` | Optimized WebP previews (each under ~300 KB), plus favicon |
| `screenshots-review/` | Desktop and mobile review screenshots — **do not upload this folder to GitHub Pages** |

There is no build step, no npm, no cookies, and no trackers.

## Deploy to GitHub Pages (when approved — do not do this yet)

Suggested account: `minifox7`. Suggested repo name: `storefront` (site would be `https://minifox7.github.io/storefront/`) or a user site `minifox7.github.io`.

1. On GitHub, signed in as **minifox7**, create a **public** repository. Do not add a license or README on GitHub if you will upload this folder as the root.
2. Upload only the site files: `index.html`, `privacy.html`, `404.html`, `.nojekyll`, `robots.txt`, and the `assets/` folder. Leave `screenshots-review/` and this note about drafts out, or keep the README and delete the screenshot folder.
3. In the repo: **Settings → Pages → Build and deployment**. Source: **Deploy from a branch**. Branch: `main` (or `master`), folder: `/ (root)`. Save.
4. Wait for the Pages URL. Then edit `index.html` and `privacy.html`:
   - Remove the draft banner (`.draft-banner`) if the live site should not say “draft”.
   - Change `<meta name="robots" content="noindex, nofollow">` to `index, follow` (and update `robots.txt`) when the site should be searchable.
   - Set `link rel="canonical"`, `og:url`, and `og:image` / `twitter:image` to **absolute** URLs, for example `https://minifox7.github.io/storefront/assets/images/og-image.webp`.
5. Custom domains and paid GitHub plans are not required. Do not buy a domain or a plan without approval.

This folder was prepared on the box. **Do not `git push` from here unless she asks.**

## After 7 December 2026, 11:33 AM KST

Remove or update the still-pack **LAUNCH** coupon line ($1 off, $2.99). The list price on Gumroad is $3.99.

## Notes baked into the draft

- The animated pack **Cozy Christmas Live Wallpapers** is already live at [https://minifox7.gumroad.com/l/vsijp](https://minifox7.gumroad.com/l/vsijp) ($2.99), confirmed on the public page on 2 Dec 2026. It is listed as a product, not as “coming soon”.
- Only **Prop & Object Studio** (AI prompt pack) is marked coming soon. There is no buy button.
- Open Graph tags currently use a relative image path; they need an absolute URL after Pages is enabled.
- The Pinterest link `https://www.pinterest.com/min2fox/` uses the confirmed account name `min2fox`. The international host was not separately verified in records (a `kr.pinterest.com` board URL appears in internal notes).
