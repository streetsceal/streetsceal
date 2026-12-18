# StreetScéal — Drogheda

*The first location live on the StreetScéal platform.*

**Live:** [drogheda.streetsceal.ie](https://drogheda.streetsceal.ie) · [drogheda.streetsceal.com](https://drogheda.streetsceal.com)

---

## Trails

Drogheda is structured as interlocking trails, each with its own stops, audio character, and geographic reach.

### The Town Trail · *Live*
Voices, memories, everyday life — the Drogheda that people remember.

| Stop | Location | Era |
|------|----------|-----|
| The Marcy Hotel (White Horse) | West Street | 1963 |
| Connolly's Shop | Shop Street | 1940s–60s |
| Millmount ↗ | Millmount Square | Ancient–present |
| St Laurence's Gate | Laurence Street | 13th century |
| St Peter's Church | West Street, Drogheda | 1921–present |
| The Quayside ↗ | West Gate / River Boyne | 18th–20th century |

### The Plunkett Trail · *In development*
A martyr's journey across Europe — from Drogheda to Ghent, Rome, London and beyond. Fully built and content-complete; held for a future release.

| Stop | Location | Era |
|------|----------|-----|
| The Quayside | West Gate / River Boyne, Drogheda | Linking stop |
| St Peter's Church | West Street, Drogheda | 1921–present |
| Loughcrew | Oldcastle, Co. Meath | 1625 |
| Pontificio Collegio Irlandese | Rome, Italy | 1647–1669 |
| St Bavo's Cathedral | Ghent, Belgium | 1 December 1669 |
| Irish College | Louvain, Belgium | 1669 |
| Tyburn | London, England | 1 July 1681 |
| Benedictine Monastery | Lamspringe, Germany | 1683–1883 |

### The Diaspora Trail · *Live*
Drogheda to Liverpool, Bordeaux and beyond — following the routes of those who left.

| Stop | Location | Era |
|------|----------|-----|
| The Quayside ↗ | West Gate, River Boyne, Drogheda | 18th–20th century |
| St Peter's Church | West Street, Drogheda | 1921–present |
| Scotland Road | Vauxhall, Liverpool, England | 1840s–1960s |
| Irish College, Bordeaux | Rue du Hâ, Bordeaux, France | 1603–18th century |
| Quai des Chartrons | Bordeaux, France | 18th century–present |

### The Megalithic Trail · *Live*
Five thousand years of continuous human presence — Newgrange, Knowth, Dowth, Fourknocks, Tara, and Loughcrew.

| Stop | Location | Era |
|------|----------|-----|
| Millmount ↗ | Millmount Square, Drogheda | Neolithic–present |
| Newgrange | Brú na Bóinne, Co. Meath | c. 3200 BC |
| Knowth | Brú na Bóinne, Co. Meath | c. 3200 BC |
| Dowth | Brú na Bóinne, Co. Meath | c. 3200 BC |
| Fourknocks | Stamullen, Co. Meath | c. 2750 BC |
| Hill of Tara | Co. Meath | Neolithic–medieval |
| Loughcrew | Oldcastle, Co. Meath | c. 3300 BC |

---

**Linking stops** connect the live trails into a single fabric:

- **The Quayside** — the departure point; links Town Trail to Diaspora Trail
- **Millmount** — a Neolithic mound within the town itself; links Town Trail to Megalithic Trail

The ↗ symbol denotes an active linking stop between two currently live trails.

---

## Folder structure

```
drogheda/
├── map.html                    # Trail picker / interactive map (loads at the bare subdomain)
├── trails.json                 # Trail + stop data consumed by map.html
├── town-trail.html             # Town Trail
├── plunkett-trail.html         # Plunkett Trail (in development)
├── diaspora-trail.html         # Diaspora Trail
├── megalithic-trail.html       # Megalithic Trail
├── plunkett-ar.html            # Shared Oliver Plunkett AR/lip-sync encounter
├── alignment-preview.html      # Dev tool — AR mouth-shape alignment testing
├── aframe.min.js               # Local A-Frame copy (Wwise integration)
├── StreetScealTest.js/.wasm/.data, WwiseAudioWorklet.processor.js  # Wwise Web audio engine
├── targets/                    # MindAR .mind files (one per AR image target)
├── audio/                      # Archive recordings and soundscapes
├── sprites/                    # AR animated figure assets (lip sync)
└── assets/images/              # Target images and documentation assets
```

---

## Adding a new stop

1. **Choose a target** — a historical photograph, plaque, mural, or building facade with sufficient visual detail for image tracking
2. **Photograph it** — straight on, even lighting, distinctive detail filling the frame
3. **Compile the `.mind` file** — upload to the [MindAR compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile), place in `targets/`
4. **Prepare audio** — export as `.mp3` or `.wav`, place in `audio/`
5. **Add to the relevant trail HTML** — add an entry to the `STOPS` array with coordinates, content text, and file paths
6. **Update `trails.json`** — add the matching entry so it appears on `map.html`
7. **Deploy** — push to GitHub; GitHub Pages builds automatically

---

## Archival sources

- **Louth County Archives** — oral history recordings including OHA/0112(1), Maura and Michael Byrne
- **Drogheda Independent** — historical press archive
- Paul Murphy — interview conducted 2020

## Credits

**Artist:** Claire Fitch · **Historian and writer:** Martina Murray
**Seed funding:** Droichead Arts, 2021 · **Archival partnership:** Louth County Archives
**Original commission:** Culture Night 2020

---

For platform-level documentation (domains, Workers, adding a new location), see the [main README](../README.md) and `StreetSceal_Town_Replication_Guide.docx` in the repo root.
