# Titan Computers — Website Redesign

Modern redesign of titan.co.nz for Titan Computers (W.E.B. Solutions (Pty) Ltd), Manzini, Eswatini.

## Deploy to Cloudflare Pages

1. Push this folder to a GitHub repo (it IS the site root — `index.html` sits at the top level).
2. In Cloudflare: Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Build settings: **Framework preset = None**, **Build command = empty**, **Output directory = /** (or `/`).
4. Deploy. Every push to the main branch now updates the preview.

## Structure

```
index.html          # the whole site (single page, all sections)
assets/
  logo.png          # Titan logo (color, for light backgrounds)
  logo-white.png    # Titan logo (white, for dark backgrounds)
  favicon.png
  brand/            # partner brand marks (normalized white monochrome)
  img/              # hero background + service card photography
_headers            # Cloudflare Pages caching/security headers
```

## Notes

- Brand palette carried over from the Titan logo: red `#e5322d`, navy `#422774`, dark `#181617`.
- All copy originates from the legacy site (titan.co.sz); only obvious grammar fixes and the country name Eswatini were updated.
- Partner marks (Lenovo, Acer, Canon, Transcend, Gigabyte, Intel, Microsoft Windows, Microsoft Office) are rendered as a normalized white-monochrome strip; Titan is a reseller of these brands (they appear on the legacy site's hero image). Replace with official partner-program assets if the client has them.
- Service photography is stock (Pexels/Shutterstock/Alamy sources via image search). For the final client build, consider licensing or swapping to the client's own photos.
- The contact form opens the visitor's email client pre-filled to sales@titan.co.sz — no backend needed. Swap to a form service (Cloudflare Workers, Formspree) whenever the client is ready.
- Office hours shown (Mon–Fri 08:00–17:00) are a placeholder — confirm with the client before presenting.
