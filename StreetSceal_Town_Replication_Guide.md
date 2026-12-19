# StreetScéal — Adding a New Location

*A step-by-step replication guide, based on the Drogheda migration (July 2026)*

> **THE PATTERN IN ONE SENTENCE**
>
> One repo, one GitHub Pages site. Every location gets its own folder; the Cloudflare Worker reads the Host header and rewrites the request to that folder. Adding a location is a repo folder, a DNS record, and one line in the Worker — nothing else in the architecture changes.

---

## Overview

This guide captures the exact process used to migrate Drogheda's four trails from the site root into `/drogheda/` and give it its own subdomain (`drogheda.streetsceal.ie` / `.com`), while `streetsceal.ie` itself became the European Google Maps landing page. Follow the same steps for the next location.

Total time for Drogheda, first time through: roughly half a day, most of it spent tracing down files and links nobody remembered existed. The next location should take a fraction of that, since the pattern and the gotchas are now known.

## Architecture recap

- Single GitHub repo, single GitHub Pages site (`streetsceal`, custom domain `streetsceal.ie` per its `/CNAME` file).
- Every location lives in its own top-level folder: `/drogheda/`, `/athlone/`, and so on.
- Each location subdomain (e.g. `drogheda.streetsceal.ie` / `drogheda.streetsceal.com`) is a Cloudflare-proxied CNAME pointing at the same GitHub Pages target.
- The `streetsceal-coi` Worker reads the Host header on every request and, for a recognised location subdomain, fetches from the origin as `streetsceal.ie` (the hostname GitHub Pages actually recognises) with the path rewritten to that location's folder.
- The root domains (`streetsceal.ie` and `streetsceal.com`) serve the map landing page unchanged, straight from the repo root.

## Before you start

Gather these first — most of the time lost on Drogheda was discovering undocumented files partway through the move.

- [ ] List every HTML page for the location, including any that aren't part of the main trail set (AR sub-pages, prototypes, dev tools).
- [ ] For each page, note every relative reference: images, audio, JS libraries, AR `.mind` targets, sprite sheets, `fetch()` calls.
- [ ] Confirm which page should load when someone visits the bare subdomain with no path (this becomes the Worker's `rootPage`).
- [ ] Confirm whether the location uses Wwise / needs `SharedArrayBuffer` (affects whether it needs a `COI_PATHS` entry).
- [ ] Confirm whether the location uses the Google Maps JavaScript API on any page (affects nothing further, since the API key restriction already covers `*.streetsceal.ie` and `*.streetsceal.com` — see Gotchas — but worth knowing before testing).

## Step 1 — Move files into the location's folder

Everything the location's pages reference by a relative path must move together, preserving the folder structure around it. Absolute paths (starting with `/` or `https://`) don't need to move, but check for them — Drogheda's `trails.json` used absolute URLs pointing at the apex domain, which needed updating separately (Step 2).

**On Drogheda, the full move list ended up being:**

- The trail HTML pages themselves, plus any AR sub-pages and dev tools that share their asset folders.
- `audio/`, `targets/`, `assets/`, `sprites/` — every folder referenced by a relative path from any of those pages.
- Local copies of shared libraries (`aframe.min.js`) and the Wwise engine build (`StreetScealTest.js`/`.wasm`/`.data`, `WwiseAudioWorklet.processor.js`) — CDN-loaded libraries don't need to move.
- `trails.json` — easy to miss, since it isn't referenced by the trail pages themselves, only by `map.html`'s `fetch('trails.json')`.

**Recommended approach: local git, not the GitHub web UI**

The GitHub web editor can rename one file at a time (which works fine for individual pages) but cannot move whole folders. For folders, clone locally and use `git mv`, which preserves file history:

```bash
cd path/to/your-repo
git checkout main
git pull

git mv town-trail.html newtown/town-trail.html
git mv audio newtown/audio
git mv assets newtown/assets
git mv targets newtown/targets
git mv trails.json newtown/trails.json
# ...repeat for every file/folder on your move list
```

Note: if files get moved by hand (drag-and-drop) instead of `git mv`, that's fine — git will still pick up the change correctly on the next `git add -A`, just as a delete+new-file pair instead of a clean rename. Either way works.

> **GOTCHA — WINDOWS VS. GITHUB PAGES FILENAMES**
>
> Windows filesystems are case-insensitive; GitHub Pages (Linux) is case-sensitive. A file that opens fine locally as `Photo.JPG` will silently 404 once live if the code actually references `photo.jpg`. Not an issue Drogheda hit, but worth a specific check if any image or audio fails to load after going live.

## Step 2 — Fix internal links

Once files are in their new folder, three categories of reference typically need updating:

### 2.1 — Links back to the trail picker

Any link that used to point at the old root `index.html` (when it was the trail-listing homepage) now needs to point at the location's own `map.html` instead, since the root `index.html` is the European landing page. On Drogheda this was a single pattern repeated across every trail page and the AR sub-page:

```
href="./index.html" → href="./map.html"
```

### 2.2 — trails.json URL fields

If `trails.json` stores full URLs for each trail (rather than relative paths), those need to point at the new subdomain:

```
"url": "https://streetsceal.ie/town-trail.html"
→
"url": "https://drogheda.streetsceal.ie/town-trail.html"
```

### 2.3 — Anything else discovered during the audit

Search every moved file for `href=`, `src=`, `fetch(`, and `window.location` before considering this step done — Drogheda turned up an AR sub-page and a `fetch('trails.json')` call that weren't obvious from the four main trail pages alone. A quick way to check nothing's been missed, from the repo root:

```bash
grep -r "index.html" newtown/*.html
# should return nothing
```

## Step 3 — DNS

In Cloudflare, add a new CNAME record on both the `streetsceal.ie` and `streetsceal.com` Cloudflare zones:

- [ ] **Type:** CNAME
- [ ] **Name:** the location name (e.g. `athlone`)
- [ ] **Target:** `streetsceal.github.io` — must match whatever your existing www/apex record targets, NOT a personal GitHub account, if the repo lives under the streetsceal org
- [ ] **Proxy status:** Proxied (orange cloud) — required, or the Worker never sees the request

> **GOTCHA — CHECK THE TARGET CAREFULLY**
>
> On Drogheda, Cloudflare's autocomplete suggested a personal GitHub account (`clairefitch.github.io`) rather than the org account that actually owns the repo (`streetsceal.github.io`). Wrong target means the subdomain resolves to nothing. Double-check against the existing www record before saving.

## Step 4 — Worker updates

### 4.1 — streetsceal-coi Worker

Add one entry to the `TOWN_HOSTS` object. This is the only routing change needed:

```javascript
const TOWN_HOSTS = {
  'drogheda.streetsceal.ie': { folder: '/drogheda', rootPage: '/drogheda/map.html' },
  'athlone.streetsceal.ie':  { folder: '/athlone',  rootPage: '/athlone/map.html' },  // new
};
```

If the new location also uses Wwise (needs `SharedArrayBuffer`), add its page to `COI_PATHS` too, using the full repo path:

```javascript
const COI_PATHS = [
  '/drogheda/town-trail.html',
  '/athlone/whichever-trail-uses-wwise.html',  // new, only if needed
];
```

### 4.2 — streetsceal-analytics Worker

Nothing to change here. Its CORS handling was updated during the Drogheda migration to allow any `*.streetsceal.ie` and `*.streetsceal.com` origin via a regex pattern, specifically so this step wouldn't need repeating for every future location. Analytics events from the new subdomain should work immediately.

### 4.3 — Google Maps API key

Also nothing to change, for the same reason — the key's HTTP referrer restrictions cover both `https://*.streetsceal.ie/*` and `https://*.streetsceal.com/*` since the Drogheda migration. If a future page on a new location subdomain uses Google Maps and still gets "This page didn't load Google Maps correctly", check the restriction has not been narrowed again, rather than assuming it needs a new entry. Also add a new pin and label for the location on the landing page map (`index.html`) — see the existing Drogheda and Madrid pins in the Google Maps init code for the pattern.

## Step 5 — Test

Run through this list in a fresh/incognito browser tab to avoid cached results from before the move:

- [ ] Apex domain (`streetsceal.ie`) still shows the European map landing page, unaffected.
- [ ] Bare location subdomain (e.g. `athlone.streetsceal.ie`) loads the correct root page (`map.html`).
- [ ] Each trail page loads on the subdomain, with images and audio intact.
- [ ] Any "back to map" or "all trails" links work, not 404.
- [ ] Any AR / cross-linked sub-pages load correctly, and their own back-links work.
- [ ] If location uses Wwise: DevTools → Network → the Wwise-enabled page → Response Headers → confirm both `cross-origin-opener-policy: same-origin` and `cross-origin-embedder-policy: require-corp` are present.
- [ ] DevTools → Network → confirm the analytics POST/OPTIONS requests to `/analytics/event` succeed (200/204), not blocked by CORS.
- [ ] If location uses Google Maps: confirm the map actually renders, not the "didn't load correctly" error.

---

## Appendix — Full gotcha list from the Drogheda migration

1. Relative vs. absolute paths look identical at a glance but behave completely differently when a page moves folders. Audit every file before moving anything, not after.
2. Files can reference each other in ways that aren't obvious from the "main" pages alone — AR sub-pages, dev/test tools, and prototypes are easy to forget until something 404s.
3. `trails.json` (or any per-location data file fetched at runtime) needs the same path audit as the HTML pages themselves — it's easy to assume it's "just documentation."
4. GitHub Pages only recognises the single custom domain listed in the repo's `/CNAME` file. A Cloudflare Worker fetching origin content for a different subdomain must explicitly fetch as that recognised hostname, with the path rewritten — simply passing the original request through will get rejected by GitHub even with correct DNS.
5. Cross-origin requests (like analytics beacons) that used to be same-origin can silently break once pages move to a subdomain. Check `Access-Control-Allow-Origin` headers on any Worker the new subdomain's pages talk to.
6. Third-party API keys (Google Maps, etc.) with HTTP referrer restrictions need every subdomain on the allowlist — wildcard patterns (`https://*.streetsceal.ie/*` and `https://*.streetsceal.com/*`) avoid repeating this per location.
7. Windows is case-insensitive, GitHub Pages is not — a filename that works locally can 404 once live if the case doesn't match exactly.
8. Cloudflare's autocomplete can suggest the wrong GitHub target if more than one GitHub account/org is in play — always verify against an existing, working DNS record rather than trusting the suggestion.

> **NEXT TIME THIS SHOULD BE FASTER**
>
> Every gotcha above was a one-time discovery, not a recurring cost — the Worker, the analytics CORS handling, and the Maps API key are already generalised for any `*.streetsceal.ie` subdomain. The remaining work per location is really just Steps 1, 2, 3, and one line in Step 4.
