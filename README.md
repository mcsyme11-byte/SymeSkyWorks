<p align="center"><img src="brand/patch/syme-skyworks-patch.png" width="180" alt="Syme Skyworks mission patch"></p>

<h1 align="center">Syme Skyworks</h1>

<p align="center">
  <em>Where the site meets the sky.</em><br>
  IT support, snow shoveling, landscaping, drone services and construction support · Canmore, Alberta · Est. 2023
</p>

<p align="center">
  <a href="https://mcsyme11-byte.github.io/SymeSkyWorks/"><strong>Visit the website →</strong></a>
</p>

---

<p align="center">
  <img src="docs/screenshots/desktop-home.jpg" width="820" alt="Syme Skyworks website home page on a desktop">
</p>

## About the business

Syme Skyworks is a locally owned business in Canmore, Alberta, founded in 2023 and run by **Malcolm Syme**. IT support is its specialty.

| Service | What it covers | Area | Rate |
|---|---|---|---|
| IT support | Computer setup and repairs, Wi-Fi and networks, security, backups, printers, software and phones, for homes and small businesses | Canmore and Banff | About $35 per hour for most jobs; ask for an exact or estimated price |
| Snow shoveling (Nov to Mar) | Driveways after snowfalls of 2 cm or more | Charles Carey | From $16 per visit, depending on the driveway and client; free quotes |
| Landscaping (Apr to Oct) | Mowing, weeding and yard cleanup | Charles Carey | Free quotes, priced per property |
| Drone services | Inspections, aerial surveys and mapping, construction progress monitoring, aerial photos and 4K video, flown with a DJI Air 3S (2+ years of flight experience) | Canmore | From $150 per session or $400 per day |
| Construction support | General labour and site support, log stripping and yurt builds, foundation help, power tool work, material runs | Canmore | From $25 per hour |

All rates are starting rates in Canadian dollars, as listed on the [Pricing page](https://mcsyme11-byte.github.io/SymeSkyWorks/pricing.html).

## The website

<table>
  <tr>
    <td width="68%"><img src="docs/screenshots/desktop-services.jpg" alt="Services section"></td>
    <td rowspan="2" valign="top"><img src="docs/screenshots/phone-home.jpg" alt="Home page on a phone"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/desktop-gallery.jpg" alt="Photo gallery"></td>
  </tr>
</table>

What the site does:

- The mission patch is the logo in the home page hero, top bar, footer, favicon and phone home-screen icon, with a simplified mark for small sizes.
- It uses the developer's shared design: navy, brass and cream, Georgia serif type, thin brass rules.
- Pages are plain HTML, CSS and JavaScript with no frameworks or web fonts. A small Python script (`tools/build.py`) assembles them from shared parts. Photos load lazily from 720 px thumbnails.
- Layouts adapt from phone to desktop, respect "reduce motion" and work by keyboard.
- Any gallery photo opens in a larger viewer.
- The snow shoveling and landscaping page has a service-area map, a sign-up and pre-season registration form, and a seasonal pop-up (snow from November to March, landscaping from April to October).
- The contact form is sent through Formspree, next to direct email and phone links.
- Every page has a description, share image, favicons, a web app manifest and a sitemap entry, and there is a matching "page not found" page.

## Pages

| Page | What's on it |
|---|---|
| `index.html` | Home: hero, IT Support and Snow Shoveling feature cards, all services, photo preview |
| `it.html` | IT support (the specialty), about $35 per hour, Canmore and Banff |
| `snow.html` | Snow shoveling and landscaping on Charles Carey: map, sign-up and pre-season form |
| `drone.html`, `construction.html` | Drone services and construction support |
| `gallery.html` | Aerial photo gallery with viewer |
| `pricing.html`, `about.html`, `faq.html`, `contact.html` | Rates, company, questions, contact form |
| `privacy.html`, `terms.html` | Privacy Policy (Alberta PIPA) and Terms of Service |

## Repository layout

```
├── src/
│   ├── pages/              Content of each page (edit these)
│   └── partials/           Shared header + menu, footer, icons, seasonal pop-up
├── tools/build.py          Builds the pages from src/ (python3 tools/build.py)
├── *.html                  Generated pages served by GitHub Pages (don't edit directly)
├── 404.html                "Page not found" page
├── assets/
│   ├── style.css           All styling (colour tokens at the top)
│   ├── site.js             Menu, dropdown, reveal, gallery viewer, seasonal tabs/map/form, pop-up
│   ├── vendor/leaflet/     Map library (Leaflet 1.9.4, BSD-2 licence)
│   ├── icons/              Favicons and app icons
│   └── img/                Photos, thumb/ (720 px), web patch, share image
├── brand/                  Logo: mission patch, marks, social preview ([brand/README.md](brand/README.md))
├── docs/                   Design guide, history, roadmap, project notes, screenshots, hand-offs
├── site.webmanifest, robots.txt, sitemap.xml
├── CHANGELOG.md
└── LICENSE                 Copyright notice (all rights reserved)
```

## Updating the site

1. Edit the page in `src/pages/` (or the shared menu/footer in `src/partials/`).
2. Run `python3 tools/build.py`.
3. Commit everything to `main`; GitHub Pages publishes within a minute or two.

After changing `assets/style.css` or `assets/site.js`, bump `VERSION` in `tools/build.py` before building so visitors get the new files. Record notable changes in [`CHANGELOG.md`](CHANGELOG.md).

## Brand

The **Syme Skyworks mission patch** is the main logo. Use the full patch at 64 px and larger, and the text-free marks below that. Full rules, files and sizes are in [`brand/README.md`](brand/README.md) and [`docs/DESIGN.md`](docs/DESIGN.md).

| Full patch | Mark (32–64 px) | Small mark (under 32 px) |
|:---:|:---:|:---:|
| <img src="brand/patch/syme-skyworks-patch.png" width="96" alt="Full patch"> | <img src="brand/mark/syme-skyworks-mark.svg" width="64" alt="Mark"> | <img src="brand/mark/syme-skyworks-mark-small.svg" width="32" alt="Small mark"> |

## Contact

**Malcolm Syme**, Founder and President
[mcsyme11@gmail.com](mailto:mcsyme11@gmail.com) · +1 (403) 679-1495 · [mcsyme11-byte.github.io/SymeSkyWorks](https://mcsyme11-byte.github.io/SymeSkyWorks/)

## Credits

Idea, design, direction and testing by Malcolm Syme. The code is written with Claude, an AI coding assistant.

---

<p align="center">
  © 2026 Malcolm Syme · mcsyme11@gmail.com · All rights reserved.<br>
  Syme Skyworks™ and the Syme Skyworks mission patch are trademarks of Malcolm Syme.<br>
  Photographs © Malcolm Syme. See <a href="LICENSE">LICENSE</a>.
</p>
