# cullisgroup.com

Website for Cullis Group, the parent company of Ethan Cullis's side projects.

A static site served by a Cloudflare Worker with static assets (same setup as bestonpaper.com and ethancullis.com).

- `public/` holds the site: `index.html`, `styles.css`, `404.html`, favicon, robots and sitemap.
- Brand font: Cormorant Garamond (Google Fonts).
- `npm run dev` previews locally, `npm run deploy` deploys with Wrangler.

cullisgroup.com and www.cullisgroup.com are attached to the Worker as custom domains (moved off Squarespace on 2026-12-11). The Google Workspace MX, SPF, DKIM and DMARC records are separate and must be kept.
