# GearBear

By ImpatientBeastStudios. Formerly called GarageManager; this repository keeps the old name so existing links keep working.

Free app for car garages on Windows and Linux: appointments, vehicles, customers, job cards and service history. Works offline; the data stays on your PC.

**Website and download: https://gearbear.impatientbeaststudios.com**

This repository holds the website and the released files: the Windows installer and exe, and from 0.17.0 the Linux package `GearBear-linux-amd64.deb` (see [Releases](https://github.com/TeddyBear1998/garagemanager/releases)). The app's source code is not public.

- `index.html`, `img/`: the website, served by Cloudflare (Worker `gearbear`, `wrangler.jsonc`) on every push
- **Edit the website pages in `src/`, then run `python3 build.py`, then commit.** `src/index.html` and
  `src/privacy.html` hold both languages (`lang` spans and `<img lang>` pairs; Latvian title and
  descriptions in `data-lv`). The build writes `index.html`, `privacy.html` (English, `/`, `/privacy`),
  `lv/` (Latvian, `/lv/`, `/lv/privacy`) and `sitemap.xml`; never edit those by hand. One address per
  language since 10.11.2026, for Google and the AdSense review. Articles (release news) are in
  `src/articles/` with `article:published_time`/`article:author` metas (the build adds Google's
  article data); the newest one is linked from the home page hero ("What's new") and the Updates box. `src/` and `build.py` are left out of
  the served site by `.assetsignore`. The script is shared by every IBS site
  (`~/Documents/impatientbeaststudios/README.md`)
- `latest.json`: the newest version; installed copies read it to show the "new version" bar. The home page reads it too:
  the "Version x.y.z" stamps in the hero and under the Download buttons (with the release date)
- `docs/`: the old address, https://teddybear1998.github.io/garagemanager/ (GitHub Pages, folder `/docs`).
  A "we've moved" page plus a copy of `latest.json`, which must stay: copies of GearBear up to
  0.12.x read their update feed from there. The release script writes both copies.
- Look: the studio's shared workshop template since 14.11.2026
  (`~/Documents/impatientbeaststudios/BRAND.md`). `workshop.css` is an unchanged copy of
  `impatientbeaststudios/kit/workshop.css` (never edit it here; ibs-tests checks it), with its fonts
  in `fonts/` and its pixel icons in `img/ui/`. `style.css` holds only GearBear's wrench-red accent
  and the page layout. The header shows the GearBear icon and `Gear`/`Bear` in the IBS Pixel font.
