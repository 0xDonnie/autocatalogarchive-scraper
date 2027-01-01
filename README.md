<h1 align="center">Auto Catalog Archive — Bulk Brochure Downloader</h1>

<p align="center">
  <i>Bulk-download PDF brochures from <a href="https://autocatalogarchive.com">autocatalogarchive.com</a> for any list of car models, in one click, from your own browser.</i>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-blue.svg" alt="License: GPL-3.0"></a>
  <a href="autocatalogarchive-bulk-downloader.user.js"><img src="https://img.shields.io/badge/version-1.5.0-brightgreen" alt="Version"></a>
  <img src="https://img.shields.io/badge/type-userscript-7c3aed" alt="Userscript">
  <a href="https://www.tampermonkey.net/"><img src="https://img.shields.io/badge/Tampermonkey-compatible-00485B?logo=tampermonkey&logoColor=white" alt="Tampermonkey"></a>
  <a href="https://violentmonkey.github.io/"><img src="https://img.shields.io/badge/Violentmonkey-compatible-663399" alt="Violentmonkey"></a>
</p>

<p align="center">
  <b><a href="https://github.com/0xDonnie/autocatalogarchive-scraper/raw/main/autocatalogarchive-bulk-downloader.user.js">⬇️ Install with one click (Tampermonkey)</a></b>
  &nbsp;·&nbsp;
  <a href="#installation">Manual install</a>
  &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp;
  <a href="#disclaimer">Disclaimer</a>
</p>

**English** · [Italiano](README.it.md)

---

## What it is

`autocatalogarchive.com` holds a huge archive of official car brochures (PDF catalogues) for almost every brand and year. There is no "download everything" button, and the site sits behind a **Cloudflare managed challenge**: external scrapers (curl, wget, Python `requests`, headless Playwright) get blocked.

This project is a **single userscript** that runs in your normal browser, where you have already passed the Cloudflare check legitimately. It:

1. adds a floating panel to any `autocatalogarchive.com` page;
2. lets you configure a list of queries (brand + a regex on the file name);
3. on **Download all**, scans the brand pages, follows pagination, collects every matching PDF and saves them into **one folder per model**.

No Node, no Python, no server, no API. Just one `.user.js` file.

---

## Installation

### 1. Install a userscript manager

- [Tampermonkey](https://www.tampermonkey.net/) (Chrome / Firefox / Edge / Safari) — recommended
- [Violentmonkey](https://violentmonkey.github.io/) (open source, Chrome / Firefox / Edge)
- [Greasemonkey](https://www.greasespot.net/) (Firefox)

### 2. Install the script

**Quick way** (recommended): click the "Install with one click" link above. Tampermonkey detects the userscript and shows the install screen. Click **Install**.

**Manual way**: open Tampermonkey → "Create a new script", delete the template, paste the contents of [the userscript file](autocatalogarchive-bulk-downloader.user.js), and press `Ctrl+S`.

Updates: Tampermonkey checks the `@version` in the header and offers the update when a new version is pushed to `main`.

### 3. Use it

1. Go to https://autocatalogarchive.com (pass the Cloudflare check the first time).
2. The **Auto Catalog Archive — Bulk Downloader** panel appears at the bottom right.
3. Edit the list (or keep the 10 defaults) and click **Download all**.

PDFs are saved in `~/Downloads/AutoCatalogArchive/<model label>/<file.pdf>`.

> **Folder routing (optional):** in Tampermonkey go to **Settings → Mode → Advanced**, and under **Download BETA** choose `Browser API`. Without it, the script falls back to a blob download and the files go to the default Downloads folder with a prefixed name (for example `AutoCatalogArchive__Mercedes-G-Class__…pdf`), which still groups them alphabetically.

> **Multiple downloads permission:** Chrome shows a banner the first time ("Allow autocatalogarchive.com to download multiple files?"). Click **Allow**, or the browser silently blocks everything after the first file.

> **If you get a burst of HTTP 403:** Cloudflare has rate-limited you. Press **F5** on the page to refresh the `cf_clearance` cookie, then click **Download all** again. Already-downloaded files are skipped. Since v1.3.0 the script backs off automatically (30 s, 60 s, 90 s) and stops after four 403s in a row with a clear message.

---

## Default models

The script starts with these pre-configured queries:

| Label | Brand path | File-name regex |
|---|---|---|
| Mercedes G-Class | `mercedes,mercedes-g-to-z` | `Mercedes-(Clase-)?G[-_0-9]` |
| Lotus (all) | `lotus` | `^Lotus-` |
| Abarth 500 | `fiat` | `Abarth-500` |
| Maybach (all) | `mercedes,mercedes-g-to-z` | `Maybach` |
| Mitsubishi Lancer Evo | `mitsubishi` | `Lancer-Evolution` |
| Porsche 911 GT3 / GT3 RS | `porsche` | `911-GT3` |
| Porsche Cayenne | `porsche` | `Cayenne` |
| Nissan Skyline | `nissan` | `Skyline` |
| Mercedes AMG (all) | `mercedes,mercedes-g-to-z` | `AMG` |
| BMW M3 | `bmw` | `BMW-M3[-_]` |

You can add, edit or delete queries. The configuration is saved locally with `GM_setValue`.

---

## Adding a model

Each entry is a **query** made of three fields:

| Field | What to put | Example |
|---|---|---|
| **label** | free name, used as the download subfolder | `Ferrari F40` |
| **brand path** | the brand slug after `autocatalogarchive.com/`, no slashes. Since v1.4.0 you can list several slugs separated by commas when a brand is split across pages | `ferrari` |
| **regex** | case-insensitive regular expression applied to the **PDF file name** | `F40` |

### Step by step

1. **Find the brand path.** Open the site, click the brand logo in the Brand Index, and read the URL after `autocatalogarchive.com/`.
2. **Add the query** in the panel: click **+ add model**, fill in label, brand path and a first, rough regex.
3. **Run it.** If the regex matches at least one file, the download starts. If it matches nothing, the log prints 10 example file names from that brand, so you can refine the regex.
4. **Refine the regex** using those examples.

### Regex cheat sheet

| Pattern | What it does |
|---|---|
| `Cayenne` | any file containing "Cayenne" |
| `^Lotus-` | file names that start with "Lotus-" |
| `911-GT3` | "911-GT3", and therefore also "911-GT3-RS" |
| `F40\|F50` | F40 or F50 |
| `F40(?!-LM)` | "F40" not followed by "-LM" |
| `\b911\b` | "911" as a whole word only |

The regex runs only on the file name, not on the full URL, and with the case-insensitive flag on.

### Common pitfalls

- **Sub-brands** sit under the parent brand: Abarth is under `/fiat/`, Maybach and AMG under `/mercedes/`, Mini under `/bmw/`.
- **Spanish naming:** some Mercedes files use Spanish names (`Mercedes-Clase-S-…`). Check the examples in the log.
- **Generations:** the file name does not always say the generation. Filter by year if you need one, e.g. `Lancer-Evolution-(200[789]|201[0-6])`.
- **Very short names** such as `S` match half the catalogue. Anchor them: `^Mercedes-S-`.

---

## How it works

The site runs **WordPress with WPBakery**. Brochures are static PDFs under `/wp-content/uploads/`. On the brand pages they are not `<a href>` links but `<div onclick="location.href='…pdf'">` elements, so the script reads the `onclick` attributes and extracts the `.pdf` URLs with a regex.

1. **Same origin.** The script runs on `autocatalogarchive.com`, so `fetch()` has no CORS problem and the session cookies (including the Cloudflare token) are sent automatically.
2. **Extraction.** It fetches `/<brand>/`, parses the HTML with `DOMParser`, and collects the PDF URLs from `onclick` attributes (with fallbacks).
3. **Pagination.** It follows `next` links if present, for future-proofing.
4. **Filter.** The regex is applied to the file name.
5. **Download.** Primary: `GM_download`, with sub-folder routing. Fallback: `fetch()` → `Blob` → an invisible `<a download>`, which always works because it inherits the browser session.
6. **Dedup.** Every downloaded URL is stored with `GM_setValue`, so later runs skip it. The **forget** button clears that memory.
7. **Politeness.** A configurable delay (700 ms by default) between downloads.

---

## Why a userscript and not a Python/Node scraper?

Tried. It does not work. The Cloudflare managed challenge blocks `curl`, `requests`, `curl_cffi` with browser TLS impersonation, and headless or stealth Playwright. The only thing that gets through is a real browser that already holds a legitimate session token. From there, everything is easy.

---

## Disclaimer

This script is meant for **personal and research use** (collectors, private archives, education). Keep in mind:

- respect the site: the default 700 ms delay is already gentle, do not lower it;
- do not redistribute the PDFs commercially: they are official manufacturer documents, not public domain;
- if autocatalogarchive.com asks you to stop, stop.

The script only downloads material that is already publicly reachable on the site by anyone using a browser.

---

## Contributing

The project is open source under **GPL-3.0**, but the `main` branch is deliberately curated: pull requests are accepted **only when they clearly improve the project**, and the author has the final word on what counts as an improvement.

**Usually accepted:** well-documented bug fixes, support for new brand templates when the site changes, features discussed in an issue first, simplifications that keep all functionality, README translations and typo fixes.

**Usually rejected:** refactors that rewrite large parts without a technical reason, unnecessary dependencies, speculative features nobody asked for, purely cosmetic changes.

**Suggested process:** open an **issue** first, wait for the author's reply, then fork, change, bump `@version`, and open a PR linked to the issue. If a PR is declined you are free to keep your fork, as long as it stays GPL-3.0 with public source.

---

## License

**[GNU General Public License v3.0 or later](LICENSE)**. In short: you may use, study, modify, redistribute and fork the script, including commercially. Any copy or modification you distribute must stay GPL-3.0 with public source, must keep the copyright and license notices, and comes with no warranty. The full text in [LICENSE](LICENSE) is authoritative.
