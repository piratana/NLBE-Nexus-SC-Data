# NLBE Nexus — Star Citizen Game Data

Geautomatiseerde Star Citizen game-data (`StarCitizenWiki/scunpacked-data` compatibel) en opgeschoonde UI-assets voor **NLBE Nexus Terminal**.

De bestanden in deze repository worden lokaal geëxtraheerd uit Star Citizen `Data.p4k` via de **NLBE Nexus Data.p4k Extractor** (`unp4k` → `unforge` → `ScDataDumper` → SVG Asset Curator → `version.json`).

---

## Snel gebruik (CDN & Raw URL's)

Voor web-apps en tools wordt **jsDelivr CDN** aanbevolen (snelle wereldwijde caching, CORS-ondersteuning en geen GitHub API rate-limits).

| Dataset | jsDelivr CDN (aanbevolen) |
| :--- | :--- |
| **Versie & build-manifest** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/version.json` |
| **Schepen (overzicht)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/ships.json` |
| **Items (alle)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/items.json` |
| **Scheepscomponenten** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/ship-items.json` |
| **FPS-uitrusting** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/fps-items.json` |
| **Vertalingen / Labels** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/labels.json` |
| **Fabrikanten** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/manufacturers.json` |
| **Starmap & handelslocaties** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/starmap.json` |
| **Commodities / Handel** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/resources/commodities.json` |
| **UI-iconen & merklogo's (index)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/assets_curated/assets_index.json` |

> **Direct zonder CDN-cache (GitHub Raw):**  
> `https://raw.githubusercontent.com/piratana/NLBE-Nexus-SC-Data/main/version.json`

### Voorbeeld (JavaScript / TypeScript)

```ts
const BASE_URL = 'https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main';

const version = await fetch(`${BASE_URL}/version.json`).then((r) => r.json());
const ships = await fetch(`${BASE_URL}/ships.json`).then((r) => r.json());
const assets = await fetch(`${BASE_URL}/assets_curated/assets_index.json`).then((r) => r.json());

console.log(`Geladen build: ${version.game_version} (${version.channel}) — ${ships.length} schepen`);
```

---

## Map- en bestandsstructuur

| Pad | Omschrijving |
| :--- | :--- |
| `version.json` | Actieve Star Citizen gamebuild (uit `build_manifest.id`), kanaal (`LIVE`/`PTU`/`EPTU`), extractiedatum en bestandstellingen. |
| `ships.json` & `ships/*.json` | Scheepsspecificaties, afmetingen, massa, SCM/max snelheden, SCU-vrachtcapaciteit en hardpoints. |
| `items.json`, `ship-items.json`, `fps-items.json`, `items/*.json` | Scheepscomponenten (shields, quantum drives, coolers, wapens), FPS-wapens, pantser en paints. |
| `labels.json` | Lokalisatiemap (`global.ini`) van interne game-tokens naar leesbare namen en omschrijvingen. |
| `manufacturers.json` | Officiële in-game fabrikanten en fabrikantcodes. |
| `starmap.json`, `trade_locations.json`, `starmap_positions.json` | Planeten, manen, stations, jump points en coördinaten. |
| `resources/` | Handelsgoederen (`commodities.json`), mining-ertsen, salvage (`resources.json`) en spawnlocaties (`locations.json`). |
| `contracts/` & `factions/` | Missieketens, contractgeneratoren, bounties en reputatie-facties. |
| `blueprints.json` & `blueprints/` | Crafting-recepten en benodigde materialen. |
| `assets_curated/` | Gefilterde, ontdubbelde 256×256 transparante `.webp`/`.png` UI-iconen en merklogo's (ingedeeld per categorie) + `assets_index.json`. |

---

## Bronnen & Disclaimer

- Data-extractie en conversie mogelijk gemaakt door [`dolkensp/unp4k`](https://github.com/dolkensp/unp4k) en [`octfx/ScDataDumper`](https://github.com/octfx/ScDataDumper).
- Schema compatibel met [`StarCitizenWiki/scunpacked-data`](https://github.com/StarCitizenWiki/scunpacked-data).

### Star Citizen Fan-Project Disclaimer

Dit is een onofficiële Star Citizen community-dataset voor **NLBE Nexus Terminal**, gemaakt zonder commerciële doeleinden en niet gelieerd aan of goedgekeurd door de Cloud Imperium-bedrijvengroep. Alle inhoud, merknamen, logo's en game-assets zijn eigendom van Cloud Imperium Rights LLC en Cloud Imperium Rights Ltd.

> *This is an unofficial Star Citizen fansite / community data repository, not affiliated with the Cloud Imperium group of companies. All content on this repository not authored by its host or users are property of their respective owners. Star Citizen®, Roberts Space Industries® and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC.*
