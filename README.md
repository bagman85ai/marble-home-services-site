# Marble Home Services — website

Static site for Marble Home Services (Paint, Floors and More), Clearwater, FL.
Same setup as aislop.casa: GitHub repo → Cloudflare Workers static assets.
Push to `main` = deploy.

## Layout
- `public/` — the site itself (index.html, 404.html, assets/)
- `wrangler.jsonc` — Cloudflare config; project name `marble-home-services-site`

## Before launch
- [ ] Replace `PHONE` in index.html (sms:/tel: links) with the real number
- [ ] Replace `INSTAGRAM_URL`, `FACEBOOK_URL`, `EMAIL` in the footer
- [ ] Buy domain, add it as a Cloudflare zone, point registrar nameservers at Cloudflare
- [ ] Attach apex + www as custom domains on the Worker
- [ ] Decide email: Cloudflare Email Routing (free forwarding) vs Google Workspace/Zoho (real mailbox)
- [ ] Google Business Profile + sitemap/robots once the domain is live

Live at https://marblehomeservices.com (Cloudflare Workers, auto-deploy on push to main).
