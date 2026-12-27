# Undalkar Vidyalaya Website

Production static frontend for Swa. Dadasaheb Undalkar Vidyalaya. The UI, copy, layout, and interactions are preserved; the project is reorganized and hardened for deployment.

## Production structure

- `index.html`: semantic, minified HTML only
- `css/style.min.css`: extracted/minified CSS
- `js/main.min.js`: extracted/minified JavaScript, loaded with `defer`
- `assets/images`: optimized WebP images
- `assets/video`: muted WebM hero video
- `_headers`: Netlify/Cloudflare Pages security and cache headers
- `vercel.json`: equivalent Vercel headers
- `robots.txt`, `sitemap.xml`: crawler metadata
- `README.md`: documentation only; excluded from public deploy output

## Asset conversion commands

Run these commands from the project root before replacing source assets. Standard `ffmpeg` is used; the generated binaries are already included.

```bash
ffmpeg -i assets/logo.png -frames:v 1 -vf "scale=300:300:flags=lanczos" -c:v libwebp -quality 86 -compression_level 6 assets/images/logo.webp
ffmpeg -i assets/bapu_undalkar.png -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/bapu_undalkar.webp
ffmpeg -i assets/rajabhau_undalkar.png -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/rajabhau_undalkar.webp
ffmpeg -ss 00:00:01 -i assets/video_1.mp4 -frames:v 1 -vf "scale=1280:720:flags=lanczos" -c:v libwebp -quality 75 -compression_level 6 assets/images/video-poster.webp
ffmpeg -i assets/video_1.mp4 -c:v libvpx-vp9 -crf 38 -b:v 0 -deadline good -cpu-used 4 -pix_fmt yuv420p -row-mt 1 -an assets/video/hero.webm
ffmpeg -i assets/logo.png -frames:v 1 -vf "scale=64:64:flags=lanczos" favicon.ico
```

The seven campus photos were converted from the original 1600x900 JPEGs without resizing. This preserves the full image dimensions and visual detail while WebP compression reduces transfer size.

```bash
ffmpeg -i "WhatsApp Image 2026-12-27 at 2.14.23 PM (1).jpeg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/campus-main-courtyard.webp
ffmpeg -i "WhatsApp Image 2026-12-27 at 2.14.23 PM (2).jpeg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/campus-new-building.webp
ffmpeg -i "WhatsApp Image 2026-12-27 at 2.14.23 PM (3).jpeg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/campus-main-gate.webp
ffmpeg -i "WhatsApp Image 2026-12-27 at 2.14.23 PM.jpeg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/campus-palm-walkway.webp
ffmpeg -i "WhatsApp Image 2026-12-27 at 2.14.24 PM (1).jpeg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/campus-corridor-1.webp
ffmpeg -i "WhatsApp Image 2026-12-27 at 2.14.24 PM.jpeg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/campus-corridor-2.webp
ffmpeg -i "WhatsApp Image 2026-12-27 at 2.19.26 PM.jpeg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/campus-front-view.webp
copy assets/images/campus-main-gate.webp assets/images/video-poster.webp

ffmpeg -i "Gemini_Generated_Image.png" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/sports-athletics-main.webp
ffmpeg -i "images.jpg" -frames:v 1 -c:v libwebp -quality 82 -compression_level 6 assets/images/sports-playground.webp
```

The campus photos are used in the admissions collage, campus slideshow, life gallery, and reel data. `campus-main-gate.webp` is also copied to `video-poster.webp` for the hero poster.

The video command produces a 720p, 24 fps, muted VP9 WebM. No MP4 fallback is needed for current evergreen browsers. For older Safari versions, add a separately compressed H.264 MP4 fallback and a `<source>` element.

## Rebuild minified code

```bash
npx --yes clean-css-cli -o css/style.min.css css/style.raw.css
npx --yes terser js/main.raw.js -c -m -o js/main.min.js
npx --yes html-minifier-terser --collapse-whitespace --remove-attribute-quotes --remove-empty-attributes --remove-redundant-attributes --remove-tag-whitespace --collapse-boolean-attributes --remove-optional-tags --use-short-doctype --output index.min.html index.html
```

Keep `style.raw.css` and `main.raw.js` only when rebuilding; they are excluded by `.gitignore`.

## Google Maps embed

The direct location link is active. The `<iframe>` currently uses `src="about:blank"` because the Google Maps short URL could not be resolved by the current network environment. Paste the exact `src` URL copied from Google Maps -> Share -> Embed a map into the clearly marked placeholder in `index.html`. The expected URL starts with `https://www.google.com/maps/embed?pb=...`.

## Security and static-form requirements

- No secrets, API keys, passwords, or private credentials are stored in the frontend.
- The inquiry form is static only. It has HTML5 validation, maxlength limits, input sanitization, and a honeypot.
- For real submissions, connect the form to Formspree, Web3Forms, or a serverless endpoint. Configure server-side validation, rate limiting, spam protection (for example Cloudflare Turnstile), and an allowlisted recipient.
- Do not expose admin/auth routes in this static frontend.
- This static site has no database port. If a backend/CMS is connected later, place the database behind a firewall, restrict inbound ports, and use least-privilege credentials.
- The CSP allows only self assets, Google Fonts, Unsplash images, and Google Maps framing. Inline scripts and inline style attributes are removed.

## Before vs after

| File | Before | After | Result |
|---|---:|---:|---|
| `index.html` | 132,154 B | 35,880 B | 72.8% smaller |
| `assets/logo.png` | 4,751,574 B | removed | duplicate removed |
| `assets/logo.avif` | 4,751,574 B | removed | duplicate removed |
| `assets/images/logo.webp` | n/a | 29,738 B | 300 px, crisp |
| `assets/bapu_undalkar.png` | 157,947 B | 11,938 B WebP | 92.4% smaller |
| `assets/rajabhau_undalkar.png` | 133,581 B | 10,370 B WebP | 92.2% smaller |
| `assets/video_1.mp4` | 17,679,389 B | 3,735,273 B WebM | 78.9% smaller |
| `assets/images/video-poster.webp` | 97,370 B | 69,704 B | 28.4% smaller |
| `campus-main-courtyard.webp` | 601,459 B JPEG | 355,000 B WebP | 1600x900 preserved |
| `campus-new-building.webp` | 487,601 B JPEG | 259,000 B WebP | 1600x900 preserved |
| `campus-main-gate.webp` | 515,862 B JPEG | 260,000 B WebP | 1600x900 preserved |
| `campus-palm-walkway.webp` | 735,379 B JPEG | 471,000 B WebP | 1600x900 preserved |
| `campus-corridor-1.webp` | 466,788 B JPEG | 236,000 B WebP | 1600x900 preserved |
| `campus-corridor-2.webp` | 469,388 B JPEG | 228,000 B WebP | 1600x900 preserved |
| `campus-front-view.webp` | 655,472 B JPEG | 396,000 B WebP | 1600x900 preserved |
| `sports-athletics-main.webp` | 10,363,236 B PNG | 1,060,000 B WebP | 2688x1512 preserved |
| `sports-playground.webp` | 68,330 B JPEG | 76,000 B WebP | 675x453 preserved |
| `css/style.min.css` | inline CSS | 21,372 B | extracted/minified |
| `js/main.min.js` | inline JS | 56,457 B | extracted/minified |

The deployable static set is below 5 MB. External Unsplash images are requested only as the page reaches them.

## Deployment checklist

1. Create a deploy folder that excludes this README:

```powershell
New-Item -ItemType Directory -Path dist -Force
Copy-Item index.html,robots.txt,sitemap.xml,favicon.ico,vercel.json,_headers -Destination dist
Copy-Item css,js,assets -Destination dist -Recurse
```

2. Replace `YOUR-DOMAIN.example` in `robots.txt` and `sitemap.xml` with the real HTTPS domain before deploying.
3. Replace the Google Maps placeholder `src`.
4. Deploy `dist` to the selected provider.

### Netlify

```bash
npx netlify-cli deploy --dir=dist --prod
```

Netlify uses `_headers`. HTTPS certificates and redirects are enabled automatically on Netlify.

### Vercel

```bash
npx vercel --prod dist
```

Vercel uses `vercel.json`. HTTPS is enabled automatically.

### Cloudflare Pages

```bash
npx wrangler pages deploy dist --project-name=undalkar-vidyalaya
```

Cloudflare Pages serves `_headers` and provisions HTTPS automatically.

## Git and rollback

The source snapshot backup is `../undalkar-vidyalaya-website-v8.zip`. It was generated because the original ZIP was not present in the Downloads folder.

```bash
git init
git add .
git commit -m "chore: production release" -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>"
git tag -a v1.0.0-prod -m "Production release"
git remote add origin https://github.com/coldsmoke07/undalkar-vidyalaya-web.git
git push -u origin main --tags
```

One-step rollback: redeploy the previous successful deployment in Netlify/Vercel/Cloudflare Pages, or run `git revert --no-edit HEAD && git push`.

## Production pass/fail

- [x] Secrets removed and frontend scan completed
- [x] External dependencies reviewed; only Google Fonts and Unsplash are used
- [x] Static form validation, sanitization, honeypot, and server-side requirements documented
- [x] HTTPS/security/cache headers configured
- [x] Backup snapshot and Git/rollback procedure provided
- [ ] Replace `YOUR-DOMAIN.example` with the real domain
- [ ] Paste the exact Google Maps embed URL

The last two items require the real production domain and a successful Google Maps embed URL lookup.
