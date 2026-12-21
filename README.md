# HazWaste Solutions — Website Before & After Showcase

**Client/site:** HazWaste Solutions — https://hazwastesolutions.com/

A before-and-after record of the HazWaste Solutions website redesign, kept as a
portfolio demonstration of website work. The **Before** state was captured on
**Dec 21, 2026** (approx. 5:29–5:32 AM ET, America/New_York), before the
redesign. Ron approved making this repository and its GitHub Pages preview
public on Dec 21, 2026; the preview pages carry
`<meta name="robots" content="noindex,nofollow">` so the archive preview is
not search-indexed.

## Before (captured Dec 21, 2026)

- **Live preview of the before clone:** open [`offline/index.html`](offline/index.html)
  (the repository root [`index.html`](index.html) redirects there, so the
  GitHub Pages URL opens the before clone directly).
- **Direct PDF captures of the live site:** [`pdfs/`](pdfs/) — all 4 content
  pages, the utility pages, and an extra homepage capture with the Olark chat
  open.
- **Screenshots:** [`screenshots/desktop/`](screenshots/desktop/) and
  [`screenshots/mobile/`](screenshots/mobile/) — full-page renders of the
  offline clone (see "How this was captured" below).
- **Logo:** [`assets/logo/Haz-Waste-Solutions.png`](assets/logo/Haz-Waste-Solutions.png)
  — the standalone header logo exactly as served by the live site
  (296×78 PNG, source:
  https://hazwastesolutions.com/wp-content/uploads/2024/07/Haz-Waste-Solutions.png).
  The footer uses a text heading, not a separate logo image.
- **Source records:** [`source-records/`](source-records/) — sitemap and
  robots.txt captures.

## After

**Redesign in progress — to be added.** The redesigned site is not finished
yet; when it is, its preview, screenshots, and notes will be added here for
the before/after comparison. No results are claimed for the redesign at this
stage.

## Pages captured

| # | Page | Source URL | Offline clone | PDF |
|---|------|-----------|---------------|-----|
| 1 | Home — "HazWaste Solutions" | https://hazwastesolutions.com/ | [offline/index.html](offline/index.html) | [pdfs/home.pdf](pdfs/home.pdf) (+ [chat open](pdfs/home-olark-chat-open.pdf)) |
| 2 | About Us | https://hazwastesolutions.com/about-us/ | [offline/about-us.html](offline/about-us.html) | [pdfs/about-us.pdf](pdfs/about-us.pdf) |
| 3 | Contact Us | https://hazwastesolutions.com/contact-us/ | [offline/contact-us.html](offline/contact-us.html) | [pdfs/contact-us.pdf](pdfs/contact-us.pdf) |
| 4 | Types of Hazardous Waste We Handle | https://hazwastesolutions.com/types-of-hazardous-waste-we-handle/ | [offline/types-of-hazardous-waste-we-handle.html](offline/types-of-hazardous-waste-we-handle.html) | [pdfs/types-of-hazardous-waste-we-handle.pdf](pdfs/types-of-hazardous-waste-we-handle.pdf) |
| 5 | Author archive — Matt Tragna (utility) | https://hazwastesolutions.com/author/mwtrag/ | [offline/author-matt-tragna.html](offline/author-matt-tragna.html) | [pdfs/author-matt-tragna.pdf](pdfs/author-matt-tragna.pdf) |
| 6 | Hello World! post (utility) | https://hazwastesolutions.com/hello-world/ | [offline/hello-world.html](offline/hello-world.html) | [pdfs/hello-world.pdf](pdfs/hello-world.pdf) |
| 7 | 404 template (utility) | captured from https://hazwastesolutions.com/types-of-waste-we-handle/ (not a real/linked page) | [offline/404.html](offline/404.html) | [pdfs/404-template.pdf](pdfs/404-template.pdf) |

## How this was captured — and its limits

- The **PDFs and the logo are direct captures** of the live site (browser
  print renderings at a 1920px desktop viewport, counters settled at
  8010+ / 48+ / 98% / 15Y+). Print CSS can differ slightly from screen
  layout; fixed chat/reCAPTCHA elements may render differently in print.
- The capture browser could not export the site's original HTML/CSS/JS,
  screenshot files, or a mobile viewport. So the **`offline/` copy is a
  reconstructed static clone**, rebuilt from the captured PDFs and page
  text, with images extracted from the PDFs. It matches the live site's
  copy, sections, colors, and layout as closely as practical, but it is
  **not** the original WordPress source and should not be treated as
  pixel-exact. The PDFs are the authoritative visual record.
- **Screenshots are renders of the offline clone** (desktop 1920px wide,
  mobile 390px wide, full page), not direct captures of the live site.
- Forms, reCAPTCHA, the Olark chat, and the animated counters are
  **visual-only / not functional** in the offline copy. Forms are disabled
  and cannot submit; there are no external tracking, chat, or reCAPTCHA
  calls. The chat-open state is preserved in
  `pdfs/home-olark-chat-open.pdf`.
- The site favicon returned 0 bytes during capture, so the site icon is
  **unverified** and not included.
- `source-records/*.xml` and `robots.txt` are **transcribed** from the
  captured PDF renderings (labeled in each file); the PDFs beside them are
  the direct captures.
- No form or chat message was submitted, no sign-in occurred, and the live
  site was not changed during capture.

## Notes spotted on the before site

- Phone numbers are inconsistent across the site: header/homepage
  (855) 754-3598, footer (855) 589-4957, Contact page body 855-589-4297.
- The Types page reuses the About page's title tag
  ("About Us | Hazardous Waste Solutions") although its heading is
  "Types Of Hazardous Waste We Handle".

## GitHub Pages preview

This package is GitHub Pages-ready: root `index.html` redirects to
`offline/index.html`, `.nojekyll` is present, and all links/assets are
relative, so it works under a project subpath such as
`/hazwaste-before-clone/`.

To enable the preview: **Settings → Pages → Build and deployment →
Deploy from a branch → Branch: `main`, folder: `/(root)` → Save.**

Warning: GitHub Pages sites are publicly available on the internet even when
published from a private repository (private-repo Pages requires a paid
plan); on GitHub Free, the repository must be public to use Pages. Ron
approved the public repo + public Pages preview for this showcase on
Dec 21, 2026, with `noindex,nofollow` on the preview pages.

## Package contents

- `index.html` — Pages entry, redirects to the before clone
- `.nojekyll` — serve files as-is on GitHub Pages
- `offline/` — reconstructed browsable clone (7 pages + `style.css` + `assets/`)
- `pdfs/` — 8 direct live-site PDF captures (7 pages + chat-open extra)
- `screenshots/desktop/`, `screenshots/mobile/` — 7 full-page PNGs each
- `assets/logo/Haz-Waste-Solutions.png` — standalone logo, exactly as served
- `source-records/` — sitemap/robots PDF captures + transcribed XML/TXT
