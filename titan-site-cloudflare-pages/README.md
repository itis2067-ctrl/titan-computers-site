# Titan Computers — Website Redesign

Modern redesign of titan.co.sz for Titan Computers (W.E.B. Solutions (Pty) Ltd), Manzini, Eswatini.

## Deploy to Cloudflare Pages

1. Push this folder to a GitHub repo (it IS the site root — `index.html` sits at the top level).
2. In Cloudflare: Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Build settings: **Framework preset = None**, **Build command = empty**, **Output directory = /** (or `/`).
4. Deploy. Every push to the main branch now updates the preview.

## Updating the site via GitHub (no deleting anything)

You never need to wipe the repo to update a file. GitHub overwrites a file when you upload a new one **with the same path**.

**Replace a file (e.g. a photo):**
1. Open the repo on GitHub → navigate into `assets/img/` (or wherever the file lives).
2. Click **Add file → Upload files**.
3. Drag in the new image **named exactly the same as the old one** (e.g. `svc-repairs.jpg` replaces `svc-repairs.jpg`).
4. Scroll down → commit ("Replace repairs photo"). GitHub keeps the old version in history — nothing is lost.

**Edit the page itself:**
1. Open `index.html` → click the **pencil** (pencil icon, top right of the code view).
2. Edit → **Commit changes** directly, or make a branch and open a PR if you want to preview first.

**Several files at once:** same Upload-files flow, drag them all in, one commit.

**What happens next:** Cloudflare Pages sees the commit and rebuilds automatically (usually 30–60 s). Watch the deploy in Cloudflare → your Pages project → **Deployments**. If the old image still shows, it's your browser cache (assets/img is cached for 24 h by `_headers`): hard-refresh with **Ctrl/Cmd+Shift+R**, or test in a private window. Bumping a filename (`svc-repairs-v2.jpg` + updating the `src` in `index.html`) busts the cache instantly if a client is being stubborn about a stale image.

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
- Service photography is watermark-free stock sourced from free/public sources (Unsplash, Pexels, vendor newsrooms, public-sector publications), machine-verified for watermarks. For the final client build, consider swapping to the client's own photos — hero background and the six re-sourced cards (remote, consulting, backup, internet, repairs) are all replaceable by dropping new files with the same filenames.
- The contact form opens the visitor's email client pre-filled to sales@titan.co.sz — no backend needed. Swap to a form service (Cloudflare Workers, Formspree) whenever the client is ready.
- Office hours shown (Mon–Fri 08:00–17:00) are a placeholder — confirm with the client before presenting.
