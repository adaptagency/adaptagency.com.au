# Adapt Agency

**AI-native delivery for websites, systems, and applications.**

This repository contains the source for [adaptagency.com.au](https://adaptagency.com.au)—a static marketing and information site for Adapt Agency. We design and build digital products with modern AI-assisted workflows, from marketing sites through to internal systems and customer-facing apps.

---

## What we do

| Capability | Description |
|------------|-------------|
| **Websites** | Fast, accessible marketing and content sites—clear messaging, solid performance, and maintainable markup. |
| **Systems** | Business workflows, integrations, and operational tooling built for reliability and clarity. |
| **Apps** | Focused web and product experiences where UX and technical fit matter. |

We use AI thoughtfully across discovery, implementation, and quality—always with human judgment on architecture, security, and what ships to production.

---

## Repository layout

The site is **static**: HTML, [Tailwind CSS](https://tailwindcss.com/) (via CDN), small inline scripts, and assets. There is no build step.

```
├── index.html          # Home (marketing, contact form, hero)
├── gallery.html        # Project gallery: masonry + lightbox, images in gallery/img/
├── privacy.html        # Privacy policy
├── terms.html          # Terms of use
├── gallery/
│   └── img/            # Optimised project screenshots (cards + lightbox source)
├── js/
│   ├── adaptagency-lang.js     # Shared i18n: session preference, home toggle, [data-i18n] apply
│   └── adaptagency-header.js   # Transparent sticky header: flips text to dark #030706 over the page's light gradient zone
├── sitemap.xml         # URL list for crawlers (update lastmod when content changes)
├── llms.txt            # AI-search support file (llms.txt standard) — about, services, links
├── robots.txt          # Crawl rules + sitemap URL
├── CNAME               # Custom domain for GitHub Pages (adaptagency.com.au)
├── .nojekyll           # Tell GitHub Pages not to run Jekyll
├── favicon.ico, favicon-512.png, apple-touch-icon.png   # Site icons
├── brand_assets/       # Logo, tokens, brand notes
└── README.md
```

**Local-only folders — not tracked, not published.** `docs/` and `scripts/` are listed in `.gitignore`. That matters because GitHub Pages serves the **repo root**: anything tracked here is publicly downloadable, so business documents live in these folders precisely to stay off the web.

- `docs/invoices/adapt-agency-invoice-form.pdf` — the Adapt Agency invoice form (fillable A4 PDF, AUD); regenerate with `scripts/build_invoice_form.py`.
- Keep **issued** invoices out of this repo entirely — the folder is local-only, but nothing client-facing belongs in a site repo at all.

If a static site generator or bundler is added later, update this section with `src/`, build commands, and deploy output.

---

## Local development

1. Clone the repository.
2. Serve the folder with any static file server, for example:

   ```bash
   npx serve .
   ```

   Or open `index.html` directly in the browser for early layout checks (some features may require a local server).

3. Edit files, refresh, and commit changes when ready.

**Internationalisation (English / Vietnamese):** Implemented in `js/adaptagency-lang.js` and loaded on every page. Each page passes its string table into `AdaptAgencyLang.init(I18N)`; the home page also passes `onAfterApply` to keep the contact form in sync.

- **Every page** has the language switch (`#lang-switch-root` / `#lang-toggle`) in the shared header; pages follow the same language as the home page for the current browser session.
- **Preference is session-scoped:** `sessionStorage` key `adaptagency-lang`, plus a session cookie `aa_lang_sess` (`path=/`, no `Max-Age`). A **new browser session defaults to English** until the user switches again.
- **Resolution order** when applying language: URL query `?aa_lang=en|vi` (then stripped with `history.replaceState` for a clean address bar), then `sessionStorage`, then `aa_lang_sess`. Internal links among `index.html`, `privacy.html`, `terms.html`, and `gallery.html` are rewritten to include `?aa_lang=…` so navigation stays consistent (needed because `file://` treats each HTML file as a separate origin and does not share `sessionStorage` between them). **Links to other origins are deliberately skipped** — the rewrite ignores anything starting with `http:`, `https:`, `//`, `mailto:` or `tel:`, so an external nav link (e.g. the Courses link to `agented.adaptagency.com.au`) is never given an `aa_lang` parameter. Use a full absolute URL for any external nav entry; a relative or protocol-relative one would be rewritten.
- **Legacy cleanup:** On init, any old persistent `adaptagency-lang` cookie from earlier deploys is cleared (`max-age=0`), and a stale `localStorage` entry with the same name is removed.
- **`pageshow` and `visibilitychange`** re-read storage so returning via the back-forward cache or refocusing the tab reapplies the correct language.

Use **`npx serve .`** for local multi-page testing over one HTTP origin; `file://` still works for layout checks but relies on the query parameter and cookie path above.

---

## Responsiveness and accessibility

- All main pages include **`width=device-width, initial-scale=1`** in the viewport meta tag.
- Layout uses Tailwind breakpoints (`sm`, `md`, `lg`, etc.), fluid type (e.g. `clamp` on key headings), and `min-h-[48px]` on primary controls where appropriate.
- Nav and header actions use a **minimum 44×44px** touch target (`.touch-target` on the home page).
- In-page anchors (`#services`, `#lead`, etc.) use **`scroll-margin-top`** so section titles are not hidden under the **sticky** header. Legal pages use **`scroll-mt-28`** on `<main>` for the same reason.
- **Home:** `max-w-7xl` content, responsive grid for hero (`md:grid-cols-…`), stacked header on small viewports (`flex-wrap` / full-width nav under the bar) and horizontal padding `px-4 sm:px-5 md:px-8`.
- **Privacy / Terms:** Narrow reading column `max-w-3xl`, horizontal padding `px-4 sm:px-6`, prose sections with `break-words` / `min-w-0`; Terms also use **`overflow-x: clip`** and Vietnamese-friendly **`word-break`** where needed.

---

## SEO (checklist)

- **Per page:** `<title>`, meta description, canonical URL, `robots`, `theme-color`, Open Graph and Twitter tags where applicable, JSON-LD on the home page and legal pages.
- **2026-12-12:** Two cards added to `gallery.html` — **Thanh's Art** (Customer Projects) and **agented** (Adapt Agency Projects). Both were captured **full-page** from their live English home pages (`https://tranchithanhart.com`, `https://agented.adaptagency.com.au`) at a 1280px viewport with `agent-browser screenshot --full`, then treated with the gallery-image pipeline: each capture is **fully loaded first** (the page is scrolled top-to-bottom so every `loading="lazy"` artwork image loads — an unscrolled full-page shot leaves the below-fold tiles blank), then resized to 1000px wide and cropped to 562px tall — **agented** from the top, **thanhsart** from y≈260 so its card shows the artist name, the quote and a full row of artwork (the very top of that page is a bare name-and-quote header with no artwork in the first 720px). Cards: `gallery/img/thanhsart.jpg` 1000×562, `gallery/img/agented.jpg` 1000×562. The **enlarged** lightbox image is the whole full-page capture (`gallery/img/full/thanhsart.jpg` 1280×5011, `gallery/img/full/agented.jpg` 1280×4609), both JPEG q80 progressive. Masters stay local (gitignored `gallery/master/`). New `alt_thanhsart` / `alt_agented` i18n keys in both EN and VI. The masonry is now **5 customer + 6 agency** cards; the lightbox collects `.gallery-card` dynamically, so no JS change was needed.
- **2026-12-03:** **Voicebot** added to the gallery (`gallery.html`, **Adapt Agency Projects** section) — card `gallery/img/voicebot.jpg` (1000×562) + full-page lightbox image `gallery/img/full/voicebot.jpg` (1280×4810), captured from `https://vb.adaptagency.com.au` via `agent-browser screenshot --full` and cropped per the gallery-image pipeline (top 720px of the 1280-wide capture → 1000px wide, JPEG q80 progressive; card 40 KB, well inside the ≤250 KB budget). New `alt_voicebot` i18n key in both EN and VI. The master `gallery/master/voicebot.png` stays local (gitignored). The masonry now runs 4 customer + 5 agency cards; the lightbox collects `.gallery-card` dynamically, so the new card needed no JS change.
- **2026-12-03:** Nav bar gained a **Courses** entry (EN) / **Khoá học** (VI) linking to the teaching site at `https://agented.adaptagency.com.au`. Added to **both** nav blocks (desktop + mobile) on all four pages — `index.html`, `gallery.html`, `privacy.html`, `terms.html` — with a `nav_courses` key added to **each page's own** EN and VI string table (each page carries its own table, so a one-page edit would have left three pages untranslated). The link is a full absolute `https://` URL, which is what keeps it safe from the i18n rewrite below.

  A fifth nav item did not fit the existing horizontal nav, so the header's horizontal nav now appears at **`lg` (1024px) and up** instead of `md`, with an adaptive gap (`lg:gap-2 xl:gap-7`, link padding `sm:px-2 xl:px-3`); below 1024px the existing **wrapped** nav carries the links. Measured after the change: no overlap at 768/800/900/1023 (wrapped nav), and the horizontal nav fits with 45px to spare at 1024 and more above. This also fixed a **pre-existing** overflow — with four items the horizontal nav already collided with the *Start a project* button below ~940px.
- **Home `og:image` / Twitter image:** points at `brand_assets/logo/adapt-agency-logo-web.svg` in this repo. Many networks prefer a **1200×630 PNG or JPG** for rich previews; add one under `brand_assets/` and point the meta tags at it if you need maximum social compatibility.
- **`sitemap.xml` and `robots.txt`:** deploy at the site root; submit the sitemap in Google Search Console if you use it.
- **Hreflang:** `alternate` links note en-AU and vi; both locales are served from the same URLs with client-side copy (common for small static sites).

---

## Domain, DNS, and hosting

| Piece | Provider | Role |
|--------|----------|------|
| **Domain registration** | GoDaddy | Owns `adaptagency.com.au`; renewal and registrar settings live here. |
| **DNS** | Cloudflare | Authoritative DNS for the zone — all records (web, mail, verification) are defined here. The web record is currently DNS-only (grey cloud): `A` records point straight at the GitHub Pages IPs (`185.199.108.153`, `.109`, `.110`, `.111`), so Cloudflare is not caching/proxying the site at present. |
| **Website hosting** | GitHub Pages | Static site served from this repo (`adaptagency/adaptagency.com.au`), `main` branch; `CNAME` (custom domain) + `.nojekyll` at the repo root. Deploy = `git push`. |
| **Email** | Namecheap | Mailbox hosting; **MX** (`premium142.web-hosting.com`) and related mail records (SPF/DKIM per Namecheap’s docs) are added in **Cloudflare**, not at GoDaddy. |

**GoDaddy setup:** Point the domain’s **nameservers** to the pair Cloudflare gives you when you add the site to Cloudflare. DNS is then no longer edited at GoDaddy for day-to-day use.

**Cloudflare setup:** Create DNS records that point web traffic to GitHub Pages: an `A` record set to the GitHub Pages IPs (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) for the apex (as configured now), and/or a `CNAME` for `www`. Keep the record grey-cloud (DNS-only) unless you want Cloudflare’s CDN and edge TLS — GitHub Pages already issues HTTPS for the custom domain. Add **MX** (and any mail CNAME/TXT records) exactly as Namecheap’s email setup instructions specify, so mail routes to Namecheap while DNS stays on Cloudflare.

---

## Deployment

1. **Push to `main`** — GitHub Pages serves the repo root automatically (no build step, no manual upload).
2. **Custom domain** is wired via the `CNAME` file at the repo root and the DNS `A` records listed above.
3. **Verify** the site loads over HTTPS after the deploy — GitHub Pages issues and renews the TLS certificate for the custom domain automatically.

No CI or FTP needed; the repository **is** the deploy artifact.

---

## Contributing

Internal or contractor changes: use feature branches, open pull requests for non-trivial work, and keep commits scoped and message clear. For content and copy, prefer small, reviewable changes.

---

## Licence & contact

© Adapt Agency. All rights reserved unless otherwise noted in this repository.

## Recent changes

- **2026-12-12:** Two cards added to the **gallery** — **Thanh's Art** (Customer Projects) and **agented** (Adapt Agency Projects) — full-page captures of both live English home pages, treated with the standard gallery pipeline (landscape card crop + full-page enlarged image; EN/VI alt keys). The masonry is now **5 customer + 6 agency** cards. Same-commit doc housekeeping: retired the stale duplicate `PROJECT.md` (its 2026-07-17 folder-reconciliation note is preserved here), merged the duplicated **DNS** row in the domain table, and refreshed `sitemap.xml` lastmod. Also fixed a **404 favicon** on `gallery.html` / `privacy.html` / `terms.html` — they still pointed at the `brand_assets/logo/mark.svg` deleted in commit `4441aa2`; they now use the root `favicon.ico` / `favicon-512.png` / `apple-touch-icon.png` like `index.html`.
- **2026-12-03:** Nav gained a **Courses** entry (EN) / **Khoá học** (VI) linking to `https://agented.adaptagency.com.au`, added to all four pages in each page's own EN/VI string table; the now-5-item nav shows horizontally at **`lg` (1024px) and up** with the wrapped nav carrying links below — this also fixed a pre-existing sub-940px overlap between the nav and the *Start a project* button.
- **2026-12-03:** Added **Voicebot** to the Projects gallery (`gallery.html`, **Adapt Agency Projects** section) — card + full-page lightbox image, bilingual `alt_voicebot` keys (details under SEO above).
- **2026-11-18:** Adapt Agency **invoice form** added as a local-only document — `docs/invoices/adapt-agency-invoice-form.pdf` (fillable A4 PDF, **AUD**), regenerated by `scripts/build_invoice_form.py`. Both sit in gitignored folders, so **nothing is published**; the form must never be committed, since Pages serves the repo root. Fields: invoice no. + date, bill-to, 12 line items (description / qty / unit price / line total), an editable **TOTAL (AUD)**, payment details and notes. *(The ABN field was removed 18 Nov 2026 on Steve's instruction — 56 fields.)*
- **2026-10-21:** Added **SmartNail** to the Projects gallery (`gallery.html`, Adapt Agency Projects section) — card (1000×562) + full-page lightbox image (`gallery/img/full/smartnail.jpg`, 1280×3293), bilingual `alt_smartnail` i18n keys. Deploy = git push.

---

**Web:** [adaptagency.com.au](https://adaptagency.com.au)

For project enquiries, use the contact channels published on the live site.
