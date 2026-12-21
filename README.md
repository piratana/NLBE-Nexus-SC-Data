# NLBE Nexus — Star Citizen Game Data

Geautomatiseerde Star Citizen game-data (`StarCitizenWiki/scunpacked-data` compatibel), ruwe `global.ini` lokalisatie en opgeschoonde UI-assets voor **NLBE Nexus Terminal**.

De bestanden in deze repository worden lokaal geëxtraheerd uit Star Citizen `Data.p4k` via de **NLBE Nexus Data.p4k Extractor** (`unp4k` → `unforge` → `ScDataDumper` → Contract Indexer → SVG Asset Curator → `version.json`).

---

## Snel gebruik (GitHub Raw & jsDelivr CDN)

- Gebruik **jsDelivr CDN** voor bestanden **onder 20 MB** (snelle wereldwijde caching, CORS-ondersteuning en ideaal voor UI-iconen en indexbestanden).
- Gebruik **GitHub Raw** voor bestanden **boven 20 MB** (`ships.json`, `fps-items.json`, `items.json`, `resources/commodity_trade_locations.json`), omdat jsDelivr bestanden groter dan 20 MB blokkeert met `HTTP 403`.

| Dataset | Aanbevolen URL |
| :--- | :--- |
| **Versie & build-manifest** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/version.json` |
| **Schepen (overzicht, > 20 MB)** | `https://raw.githubusercontent.com/piratana/NLBE-Nexus-SC-Data/main/ships.json` |
| **Items (alle, > 20 MB)** | `https://raw.githubusercontent.com/piratana/NLBE-Nexus-SC-Data/main/items.json` |
| **FPS-uitrusting (> 20 MB)** | `https://raw.githubusercontent.com/piratana/NLBE-Nexus-SC-Data/main/fps-items.json` |
| **Scheepscomponenten** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/ship-items.json` |
| **Blauwdrukken** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/blueprints.json` |
| **Blauwdruk-contracten (snelle index)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/contracts_blueprints.json` |
| **Wikelo-contracten (snelle index)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/contracts_wikelo.json` |
| **Lokalisatie (ruwe CIG `global.ini`)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/global.ini` |
| **Vertalingen / Labels (JSON)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/labels.json` |
| **Fabrikanten** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/manufacturers.json` |
| **Starmap & posities** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/starmap_positions.json` |
| **Ertsen & mijnbouwlocaties** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/resources/locations.json` |
| **Commodities / Handel** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/resources/commodities.json` |
| **UI-iconen & merklogo's (index)** | `https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main/assets_curated/assets_index.json` |

> **Direct zonder CDN-cache (GitHub Raw voor elk bestand):**  
> `https://raw.githubusercontent.com/piratana/NLBE-Nexus-SC-Data/main/<pad>`

### Voorbeeld (JavaScript / TypeScript)

```ts
const CDN_URL = 'https://cdn.jsdelivr.net/gh/piratana/NLBE-Nexus-SC-Data@main';
const RAW_URL = 'https://raw.githubusercontent.com/piratana/NLBE-Nexus-SC-Data/main';

const version = await fetch(`${CDN_URL}/version.json`).then((r) => r.json());
const ships = await fetch(`${RAW_URL}/ships.json`).then((r) => r.json());
const blueprintContracts = await fetch(`${CDN_URL}/contracts_blueprints.json`).then((r) => r.json());
const assets = await fetch(`${CDN_URL}/assets_curated/assets_index.json`).then((r) => r.json());

console.log(
  `Geladen build: ${version.game_version} (${version.channel}) — ${ships.length} schepen, ${blueprintContracts.length} blueprint-contracten`
);
```

---

## Map- en bestandsstructuur

| Pad | Omschrijving |
| :--- | :--- |
| `version.json` | Actieve Star Citizen gamebuild (uit `build_manifest.id`), kanaal (`LIVE`/`PTU`/`EPTU`), extractiedatum en bestandstellingen. |
| `global.ini` | Originele, ongewijzigde Engelse CIG lokalisatie (`Data/Localization/english/global.ini`) voor de NLBE Slimme HUD / DataInjector. |
| `labels.json` | JSON-lokalisatiemap van interne game-tokens naar leesbare namen en omschrijvingen. |
| `ships.json` & `ships/*.json` | Scheepsspecificaties, afmetingen, massa, SCM/max snelheden, SCU-vrachtcapaciteit en hardpoints. |
| `items.json`, `ship-items.json`, `fps-items.json`, `items/*.json` | Scheepscomponenten (shields, quantum drives, coolers, wapens), FPS-wapens, pantser en paints. |
| `blueprints.json` & `blueprints/` | Crafting-recepten, kwaliteits-modifiers en benodigde materialen. |
| `contracts_blueprints.json` | Snelle voorgeïndexeerde bundel van alle contracten met Blueprint-beloningen (vervangt volledige `contracts/` clone). |
| `contracts_wikelo.json` | Snelle voorgeïndexeerde bundel van alle Wikelo SwapVault-contracten (inclusief `RewardItems` en `HaulingOrders`). |
| `contracts/` & `factions/` | Volledige missieketens, contractgeneratoren, bounties en reputatie-facties. |
| `manufacturers.json` | Officiële in-game fabrikanten en fabrikantcodes. |
| `starmap.json`, `trade_locations.json`, `starmap_positions.json` | Planeten, manen, stations, jump points en coördinaten. |
| `resources/` | Handelsgoederen (`commodities.json`), mining-ertsen & salvage (`resources.json`), spawnlocaties (`locations.json`) en handelslocaties (`commodity_trade_locations.json`). |
| `assets_curated/` | Gefilterde, ontdubbelde 256×256 transparante `.webp`/`.png` UI-iconen en merklogo's (ingedeeld per categorie) + `assets_index.json`. |

---

## Bronnen & Disclaimer

- Data-extractie en conversie mogelijk gemaakt door [`dolkensp/unp4k`](https://github.com/dolkensp/unp4k) en [`octfx/ScDataDumper`](https://github.com/octfx/ScDataDumper).
- Schema compatibel met [`StarCitizenWiki/scunpacked-data`](https://github.com/StarCitizenWiki/scunpacked-data).

### Star Citizen Fan-Project Disclaimer

Dit is een onofficiële Star Citizen community-dataset voor **NLBE Nexus Terminal**, gemaakt zonder commerciële doeleinden en niet gelieerd aan of goedgekeurd door de Cloud Imperium-bedrijvengroep. Alle inhoud, merknamen, logo's en game-assets zijn eigendom van Cloud Imperium Rights LLC en Cloud Imperium Rights Ltd.

> *This is an unofficial Star Citizen fansite / community data repository, not affiliated with the Cloud Imperium group of companies. All content on this repository not authored by its host or users are property of their respective owners. Star Citizen®, Roberts Space Industries® and Cloud Imperium® are registered trademarks of Cloud Imperium Rights LLC.*
