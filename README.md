<p align="center"><img src="assets/banner.svg" width="100%" alt="United Kingdom: 111,885 API endpoints for AI agents. agentpopulation.com."></p>

# United Kingdom API endpoints

**111,885 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 501 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/United_Kingdom_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 111,885.

Selection rule: rows where `country` is `GB` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/United_Kingdom_API_Endpoints_AgentPopulation_part01.csv.gz` | 111,885 |
| `data/United_Kingdom_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/United_Kingdom_API_Services_AgentPopulation.csv` | 501 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Esri UK (ArcGIS Online) | services.arcgis.com | 20,124 |
| InstantAtlas at ESRI (UK) Limited (ArcGIS Online) | services1.arcgis.com | 19,269 |
| statutoryinstruments-api.parliament.uk | statutoryinstruments-api.parliament.uk | 7,718 |
| UWE Spatial (ArcGIS Online) | services1.arcgis.com | 5,557 |
| University of Exeter (ArcGIS Online) | services5.arcgis.com | 4,619 |
| East Riding of Yorkshire Council (ArcGIS Online) | services6.arcgis.com | 3,062 |
| Centre for Geographical Information and Geomatics - QUB (ArcGIS Online) | services3.arcgis.com | 1,906 |
| nrfaapps.ceh.ac.uk | nrfaapps.ceh.ac.uk | 1,604 |
| Esri UK Education (ArcGIS Online) | services.arcgis.com | 1,365 |
| LUC (ArcGIS Online) | services2.arcgis.com | 1,334 |

## Examples

- [Strategic Housing Land Availability Assessment](https://maps.wigan.gov.uk/arcgis/services/Policy/SHLAA/MapServer/WMSServer?request=GetCapabilities&service=WMS) · maps.wigan.gov.uk · 2026-12-16
- [RouteInfo](https://services.arcgis.com/Y7hC7gPffHRQDDEa/arcgis/rest/services/Walking_Route_from_Cricklewood_Station_to_The_Visitor_Pavilion/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Related Argent GIS Portal (ArcGIS Online) · 2026-12-19
- [County Wildlife Sites](https://services-eu1.arcgis.com/GrrJfmUQO9ebbsKc/arcgis/rest/services/Saltash_SSP_Map_v5_WFL1/FeatureServer/37/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ONH (ArcGIS Online) · 2026-12-19
- [Ep3 Palisade](https://services5.arcgis.com/KEZIbVsXEvL1ZLY5/arcgis/rest/services/Black_Loch_Episode_3/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · AOC Archaeology Group (ArcGIS Online) · 2026-12-20
- [Ctry Census NM 2077 1](https://services.arcgis.com/qHLhLQrcvEnxjtPr/arcgis/rest/services/Southwark_Census_NM_2077_1/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri UK (ArcGIS Online) · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 110,281, xml 1,179, csv 224, geojson 201.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
