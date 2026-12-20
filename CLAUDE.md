<p align="center"><img src="brand/patch/syme-skyworks-patch.png" width="110" alt="Syme Skyworks mission patch"></p>

# Instructions for Claude working in this repository

This is the public website of **Syme Skyworks**, Malcolm Syme's IT support, snow shoveling, drone services and construction support business in Canmore, Alberta. It is published by GitHub Pages from `main` at https://mcsyme11-byte.github.io/SymeSkyWorks/.

## Start every new chat here

- Also read the CMGitR baseline (mcsyme11-byte/CMGitR): README road plan, CORE-RULES.md, NO-AI-SLOP.md. This repository's own rules win, except that CMGitR's safety, privacy, confidentiality and accuracy rules are the minimum.

## Standing rules

- **This site is public.** No street address, school, age, PC names or file paths. Contact details are limited to: Malcolm Syme, mcsyme11@gmail.com, +1 (403) 679-1495, and the service areas below.
- **Credit and trademark lines stay on everything** (site footer, README, docs, brand files): "© 2026 Malcolm Syme · mcsyme11@gmail.com" and "Syme Skyworks™ and the Syme Skyworks mission patch are trademarks of Malcolm Syme."
- **Facts:** founded in 2023 (confirmed by Malcolm). DJI Air 3S; 2+ years of flight experience. Snow shoveling: driveways from $16 per visit (depends on driveway and client), after snowfalls of 2 cm or more (depends on client and location), free quotes. Landscaping: free quotes. IT support: about $35 per hour average for most jobs; price depends on the job, contact for an exact or estimated price.
- **Service areas (confirmed by Malcolm):** IT support covers Canmore and Banff (IT is his specialty; feature it with snow shoveling). Drone services and construction support cover all of Canmore. Snow shoveling and landscaping cover Charles Carey only. The map ring (210 m) is centred on the middle of the Charles Carey loop; never add a pin, marker or street address for his house.
- **Seasonal pop-up:** snow shoveling November–March, landscaping April–October, shown once per visitor per season (add `?nopopup` to a link to suppress it). Only state facts Malcolm has confirmed; never invent clients, reviews or achievements.
- **Look:** follow `docs/DESIGN.md` (the shared navy, brass and cream "old money" design). Big visual changes start as a preview Malcolm approves.
- **Logo:** the mission patch is the main logo. Follow `brand/README.md` for which version to use at which size.
- **Performance:** animate only `transform` and `opacity`; no `backdrop-filter`, custom cursors or per-frame scroll handlers.
- **Pages are generated.** Edit page content in `src/pages/<name>.html` and the shared header, menu, footer, icons and pop-up in `src/partials/`, then run `python3 tools/build.py` and commit the regenerated root `.html` files. Never edit the root `.html` pages directly (except `404.html`).
- **Caching:** after changing `assets/style.css` or `assets/site.js`, bump `VERSION` in `tools/build.py` and rebuild.
- **Contact form** posts to Formspree `https://formspree.io/f/xykokpwd`. Do not change the endpoint unless Malcolm asks.
- **Record changes** in `CHANGELOG.md`, and major ones in `docs/HISTORY.md`.
- **Other chats own other repos.** The portfolio (`mcsyme11-byte.github.io`) belongs to the portfolio chat; write a hand-off in `docs/handoffs/` instead of changing it from here.
- When Malcolm asks a question, answer it only; change nothing until he says go.
- Before calling a change done, check it at desktop and phone widths and look for console errors.

---

<p align="center">
  <img src="brand/mark/syme-skyworks-mark.svg" width="36" alt="Syme Skyworks mark"><br>
  <sub>© 2026 Malcolm Syme · mcsyme11@gmail.com · All rights reserved.<br>
  Syme Skyworks™ and the Syme Skyworks mission patch are trademarks of Malcolm Syme.</sub>
</p>
