<p align="center"><img src="brand/patch/syme-skyworks-patch.png" width="110" alt="Syme Skyworks mission patch"></p>

# Changelog

## 2026-12-20 · CMGitR baseline adopted

### Changed
- Decided Dec 20, 2026: the repository follows the CMGitR baseline (mcsyme11-byte/CMGitR). `CLAUDE.md` gains a "Start every new chat here" section that points to it. This repository's own rules still apply on top.

## 2026-11-23 · Menu alignment and Back buttons

### Fixed
- Desktop menu: "More Services" sat lower than the other items (different line height). Every menu item now uses the same box, so all text lines up; spacing tightened slightly.

### Added
- Back buttons at the top and bottom of the Privacy Policy and Terms of Service. They return to the previous page on the site, or to the home page if there isn't one.

## 2026-11-23 · Multi-page site

### Changed
- The single long page is now separate pages: Home, IT Support, Snow & Yards, Drone, Construction, Gallery, Pricing, About, FAQ and Contact, plus Privacy and Terms.
- New menu with a "More Services" dropdown and current-page highlight; three-column footer menu.
- Pages are generated from `src/` by `tools/build.py` (shared header, footer, icons and pop-up).
- Home shows the IT Support and Snow Shoveling feature cards, all services and a six-photo preview linking to the gallery.
- Service pages end with a call to action that opens the contact form with the service pre-selected.
- Sitemap lists every page.

## 2026-11-23 · IT support, snow shoveling and landscaping

### Added
- Snow Shoveling & Landscaping section (`#seasonal`): tabs, service-area map with a 210 m ring around the Charles Carey loop, and a sign-up / pre-season registration form.
- Seasonal pop-up: snow shoveling (November–March) and landscaping (April–October), shown once per visitor per season.
- Service cards, two seasonal pricing cards (snow from $16 per visit; landscaping free quote) and two FAQ answers.
- Leaflet 1.9.4 map library in `assets/vendor/leaflet/` (served from the site, no outside script host); OpenStreetMap tiles, dimmed to match the site.

- **IT Support** section (`#it`): our specialty, eight service tiles, free quotes, "Get IT Help" buttons that pre-select IT support in the contact form; IT card in Services and Pricing; IT FAQ.
- `privacy.html` (Privacy Policy, Alberta PIPA) and `terms.html` (Terms of Service), linked from the footer and under both forms.
- IT support pricing: about $35 per hour average for most jobs.
- "What we do best" feature cards for IT Support and Snow Shoveling right under the hero.

### Changed
- Hero now leads with IT Support and Snow Shoveling; facts strip updated; drone and construction stay in Services.
- Service areas: IT support in Canmore and Banff; drone and construction across Canmore; snow shoveling and landscaping on Charles Carey.
- Menu: added "IT Support" and "Snow & Yards"; Services and FAQ moved to the footer menu; compact menu now starts below 1240 px wide so it never overflows.
- Section backgrounds re-alternated around the new section.

## 2026-11-20 · Branding and copyright on every file

### Added
- Mission patch at the top, and the standard © and trademark footer at the bottom, of every document (changelog, design guide, history, repo rules, logo guide, hand-off).
- Copyright written into the file details of every photo, icon and screenshot (36 images; pictures unchanged).
- Visible © and trademark line on the 404 page.
- Credit in `robots.txt`, `sitemap.xml` and `site.webmanifest`.
- `brand/social-preview.png`: branded 1280 × 640 card for GitHub link previews.

## 2026-11-17 · Published, and repo filled in

### Added
- Site published on GitHub Pages: https://mcsyme11-byte.github.io/SymeSkyWorks/
- `404.html` "Off the flight plan" page, `robots.txt`, `sitemap.xml`, `.nojekyll`.
- Canonical link, full share-image address and business details for search engines.
- Professional `README.md` with screenshots, `LICENSE` (all rights reserved) and `CLAUDE.md` repo rules.

### Changed
- Founding year 2023 confirmed by Malcolm.

## 2026-11-17 · Website v2 and new logo

### Added
- Mission patch adopted as the main logo (hero, footer and share image).
- `brand/mark/`: simplified mark without ring text (32–64 px) and a small favicon mark (under 32 px).
- Favicons (`favicon.svg`, `favicon.ico`), Apple touch icon, 192/512 px app icons and `site.webmanifest`.
- Gallery viewer (select a photo to enlarge it).
- Phone number in Contact; service dropdown in the form.
- `README.md`, `brand/README.md`, `docs/DESIGN.md`, `docs/HISTORY.md`, this changelog.
- Credit and trademark lines in the footer.

### Changed
- Full redesign in the shared navy, brass and cream look with Georgia serif type.
- Photos moved from inside `index.html` into `assets/img/` with 720 px thumbnails; page size down from about 4.2 MB.
- Emoji icons replaced with original line icons.
- Section order: Services, Drone, Construction, Gallery, Pricing, About, FAQ, Contact.
- "Est. 2024" corrected to "Est. 2023".

### Removed
- Old text logo, blue colour scheme and Bebas Neue / DM fonts.
- Custom cursor, aurora, shooting stars and scroll progress bar.
- Street address from the public page.

The contact form endpoint (Formspree) is unchanged.

---

<p align="center">
  <img src="brand/mark/syme-skyworks-mark.svg" width="36" alt="Syme Skyworks mark"><br>
  <sub>© 2026 Malcolm Syme · mcsyme11@gmail.com · All rights reserved.<br>
  Syme Skyworks™ and the Syme Skyworks mission patch are trademarks of Malcolm Syme.</sub>
</p>
