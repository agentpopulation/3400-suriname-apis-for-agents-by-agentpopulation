<p align="center"><img src="assets/banner.svg" width="100%" alt="Suriname: 3,413 API endpoints for AI agents. agentpopulation.com."></p>

# Suriname API endpoints

**3,413 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 13 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Suriname_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 3,413.

Selection rule: rows where `country` is `SR` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-17 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Suriname_API_Endpoints_AgentPopulation_part01.csv.gz` | 3,413 |
| `data/Suriname_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Suriname_API_Services_AgentPopulation.csv` | 13 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| NV EBS - NV EnergieBedrijven Suriname (ArcGIS Online) | services1.arcgis.com | 3,253 |
| GISsat (ArcGIS Online) | services1.arcgis.com | 68 |
| Lybra (ArcGIS Online) | services2.arcgis.com | 21 |
| Algemeen Bureau voor de Statistiek (ArcGIS Online) | services5.arcgis.com | 14 |
| Gistraining (ArcGIS Online) | services3.arcgis.com | 14 |
| Suriname Online (ArcGIS Online) | services.arcgis.com | 10 |
| MI-GLIS (ArcGIS Online) | services2.arcgis.com | 9 |
| Ministerie van Onderwijs, Wetenschap en Cultuur (ArcGIS Online) | services2.arcgis.com | 6 |
| Ministerie Grondbeleid en Bosbeheer (ArcGIS Online) | services8.arcgis.com | 5 |
| Stichting Gebouwd Erfgoed Suriname SGES (ArcGIS Online) | services5.arcgis.com | 5 |

## Examples

- [SME DISTRICT 0](https://services8.arcgis.com/S0V7zshoRHVGUAaD/arcgis/rest/services/a0000000a_spx/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Ministerie Grondbeleid en Bosbeheer (ArcGIS Online) · 2026-12-17
- [OSG Masten Colakreeklijn](https://services1.arcgis.com/dDudzGKePBka4Y2c/arcgis/rest/services/Colakreeklijn_WFL1/FeatureServer/5/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NV EBS - NV EnergieBedrijven Suriname (ArcGIS Online) · 2026-12-19
- [UGPrim Tijgerkreeklijn OSN 20240731](https://services1.arcgis.com/dDudzGKePBka4Y2c/arcgis/rest/services/12KV_OSN_TIJGERKREEKLIJN_20240731_WFL1/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NV EBS - NV EnergieBedrijven Suriname (ArcGIS Online) · 2026-12-20
- [OHSEC Laterietwegllijn OSF 12042026](https://services1.arcgis.com/dDudzGKePBka4Y2c/arcgis/rest/services/12KV_OSF_LATERIETWEG_12042026_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NV EBS - NV EnergieBedrijven Suriname (ArcGIS Online) · 2026-12-20
- [US20250805-04](https://services1.arcgis.com/dDudzGKePBka4Y2c/arcgis/rest/services/MAP20250805_04_WFL1/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · NV EBS - NV EnergieBedrijven Suriname (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 3,413.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
