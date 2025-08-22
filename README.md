# 11ONE — Family Landing (Starter)

This folder contains a ready-to-deploy static site for **11ONE** (family-first).

## Files
- `index.html` — landing page with hero, features, and a waitlist form placeholder
- `assets/style.css` — site styles (CSS variables for quick theming)
- `assets/logo-11one.png` — simple brandmark
- `assets/favicon.ico` / `assets/favicon.png` — favicon
- `assets/og-image.png` — social sharing image (1200×630)

## Deploy (Netlify / Vercel)
1. Create a new site and upload this folder (or connect a repo).
2. Set your domain (e.g., **join11one.com**). Point DNS as directed by your host:
   - `A` / `ALIAS` for apex; `CNAME` for `www`.
3. Add a 301 redirect from any secondary domains (e.g., `11one.app`, `11one.family`, `11onehome.com`) to **https://join11one.com**.

## Email Signup
Replace the `<form>` in `index.html` with your provider's embed:
- **ConvertKit**: replace the whole form with their `<script>` embed.
- **MailerLite / Beehiiv**: paste their HTML snippet; keep CSS as-is.
- If your provider gives you a POST URL, set it as the form `action` and remove the JS alert.

## SEO & Social
- Update `<title>` and `<meta name="description">` in `index.html`.
- The Open Graph image is `assets/og-image.png`. Swap if you prefer.

## Styling
Change brand colors in `assets/style.css`:

```
:root{--bg:#fff;--fg:#172028;--accent:#6F8F4D;--soft:#F5F6F8}
```

## Copyright
© 2025 11ONE. All rights reserved.
