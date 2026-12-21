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

#### Bronnen en Disclaimer
Data-extractie en conversie mogelijk gemaakt door dolkensp/unp4k en octfx/ScDataDumper.
Schema compatibel met StarCitizenWiki/scunpacked-data.
Fan-project disclaimer: Dit is een onofficiële community-dataset voor NLBE Nexus Terminal en is niet gelieerd aan Cloud Imperium Games (CIG) of Roberts Space Industries (RSI). Star Citizen® en alle bijbehorende handelsmerken en assets zijn eigendom van Cloud Imperium Rights LLC.
