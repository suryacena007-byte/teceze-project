# Teceze Homepage

Static homepage. One self-contained `index.html` — no build step, no dependencies,
no framework. Everything (CSS, fonts, JS runtime, industry and insight imagery) is
inlined into the single file.

## Deploy to Vercel

1. Push this folder to a GitHub repo.
2. In Vercel: **Add New → Project → Import** that repo.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Deploy.

Vercel serves `index.html` at the root automatically. Nothing else to configure.

## Deploy anywhere else

Any static host works — Netlify, Cloudflare Pages, GitHub Pages, S3, or a plain
web server. Upload `index.html`. That is the whole site.

To preview locally, just open `index.html` in a browser.

## One thing to know before going live

Seven brand logos and eight service and case-study images are **hot-linked from
teceze.com** rather than bundled:

- `teceze.com/wp-content/uploads/2026/05/logo.webp` (header and footer logo)
- six partner logos in the Trusted By marquee
- six service images in Core Services
- two case-study images

They load fine as long as teceze.com stays up and does not block hot-linking. For
production you should download those files, commit them to an `img/` folder here,
and repoint the `src` attributes. Everything else is already embedded.

## Editing

`index.html` is compiled output — it is minified-ish and hard to hand-edit. Ask for
changes to be made in the design source and re-exported instead.
