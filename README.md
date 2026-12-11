# cullisgroup.com

Website for Cullis Group, the parent company of Ethan Cullis's side projects.

A static site served by a Cloudflare Worker with static assets (same setup as bestonpaper.com and ethancullis.com).

- `public/` holds the site: `index.html`, `styles.css`, `404.html`, favicon, robots and sitemap.
- Brand font: Cormorant Garamond (Google Fonts).
- `npm run dev` previews locally, `npm run deploy` deploys with Wrangler.

The custom domain is not attached yet. cullisgroup.com still points at Squarespace; switching it over means removing the Squarespace A/CNAME records and adding the domain to the Worker. Keep the Google Workspace MX, SPF, DKIM and DMARC records.
