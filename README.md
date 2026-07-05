# DynamicDeepSKY — Homepage

Static homepage for [DynamicDeepSKY](https://dynamicdeepsky.com) — Augmented Reality (AR) products
for astronomy. A renewed, self-hosted version of the previous Wix site
(`dynamicdeepsky.wixsite.com/home`), built with plain HTML/CSS/JS so it can be hosted anywhere for free.

## Structure

```
index.html          # single-page homepage (all sections)
css/style.css       # styles (light, engineering-style product page)
js/main.js          # minimal script: mobile menu + footer year
assets/img/         # optimized product images (from the original site)
assets/favicon.png
.nojekyll           # tells GitHub Pages to serve files as-is
```

No build step, no frameworks — edit the HTML and push.

## Deploy on GitHub Pages

1. Create a new GitHub repository (e.g. `dds_homepage` or `<username>.github.io`).
2. Push this folder:
   ```bash
   git init
   git add .
   git commit -m "DynamicDeepSKY homepage"
   git branch -M main
   git remote add origin https://github.com/<username>/<repo>.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages → Source: Deploy from a branch**, select `main` / `/ (root)`.
4. The site goes live at `https://<username>.github.io/<repo>/` within a minute or two.

### Connect your custom domain later

1. **Settings → Pages → Custom domain**: enter your domain (e.g. `dynamicdeepsky.com`) — this creates a `CNAME` file in the repo.
2. At your DNS provider add:
   - `A` records for the apex domain → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` record for `www` → `<username>.github.io`
3. Tick **Enforce HTTPS** once the certificate is issued.
4. After the domain is live, update the `og:url` / `og:image` meta tags in `index.html` to absolute URLs.

## Content notes

- **Blog**: the News section links to posts still hosted on the old Wix blog. Replace or remove those
  links when the Wix site is retired.
- **Support downloads** point to their original external hosts (Read the Docs, Dropbox, Google Drive) —
  they keep working independently of Wix.
- **Fonts** are loaded from Google Fonts (Inter) with system fallbacks.
- All images were pulled from the original site at full resolution and optimized (WebP/JPEG, ~2 MB total).
- Some images in `assets/img/` are not used on the page (`logo-mark.png`, `astroid-multi.webp`,
  `efinder-scope.jpg`, `efinder-on-scope.webp`, `camera-forms.webp`, `metaverse.webp`, `ar-stand.webp`,
  `ui-armap.jpg`, `ui-skymap.jpg`, `ui-finder.jpg`, `ui-target.jpg`, `web-address.gif`) — kept as
  rescued assets for future product/sub pages.

## Local preview

```bash
python3 -m http.server 8080
# open http://localhost:8080
```
