# Global Unrest — Daily Verified OSINT Feed

Maintained by **Peppi Labs** ([`PeppiLabs/global-conflict-feed`](https://github.com/PeppiLabs/global-conflict-feed)) for the **Global Unrest** 3D globe layer in [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view).

This repository contains the daily verified snapshot of global armed conflicts, civil unrest, insurgencies, political crises, and border/maritime standoffs across all **346 countries and territories**, audited by a multi-agent verification pipeline and a **3-Agent Review Board**.

---

## Latest Daily Batch Snapshot

- **Batch Date**: `2026-12-06`
- **Generated At**: `2026-12-06T14:07:51.345Z`
- **Total Countries & Territories Monitored**: **346**
- **Countries with Active Unrest / Conflict**: **135**
- **Baseline Peaceful / Stable Countries**: **211**
- **Active Geocoded Conflict & Unrest Zones**: **77**
- **3-Agent Review Board Rulings**: **1092**

---

## Live Feed Endpoints (GitHub Pages)

Every copy of **God's Eye View** with the Global Unrest layer automatically pulls the latest daily batch from these static endpoints:

| Feed Artifact | GitHub Pages URL | Description |
| :--- | :--- | :--- |
| **Full Portable Bundle (`bundle.json`)** | `https://peppilabs.github.io/global-conflict-feed/latest/bundle.json` | Complete 260-country dataset, geocoded conflict zones, 1-page briefs, citations, and 3-Agent Review Board transcripts |
| **Simplestyle GeoJSON (`conflicts.geojson`)** | `https://peppilabs.github.io/global-conflict-feed/latest/conflicts.geojson` | Geodesic footprint polygons + epicenter pins for GIS tools (QGIS, ArcGIS, Mapbox) and drag-and-drop import |
| **Ground-Clamped KML (`conflicts.kml`)** | `https://peppilabs.github.io/global-conflict-feed/latest/conflicts.kml` | KML 2.2 surface-clamped thermal polygons for Google Earth and stock God's Eye View |
| **Feed Manifest (`index.json`)** | `https://peppilabs.github.io/global-conflict-feed/index.json` | Batch metadata, timestamps, counts, and endpoint index |
| **Per-Country JSON Dossier** | `https://peppilabs.github.io/global-conflict-feed/latest/countries/{ISO3}.json` | Country-level JSON dossier (e.g., `USA.json`, `UKR.json`, `SDN.json`) |
| **Per-Country 1-Page Brief** | `https://peppilabs.github.io/global-conflict-feed/latest/countries/{ISO3}.md` | 1-page Markdown country summary with citations and URLs |

---

## Multi-Agent Verification & 3-Agent Review Board Architecture

Each daily batch is produced by a three-tier verification workflow:

1. **Country Collector Agent (1 per country across 260 countries/territories)**: Sweeps daily open-source reporting to compile a 1-page national unrest summary and extract geocoded conflict/unrest zones with structured metadata (type, scale tier 1–5, geographic coverage radius in km, duration category, and primary source citations with URLs).
2. **Veracity-Checking Auditor Agent**: Cross-examines every extracted claim against linked citations to verify geographic coordinates, actor attribution, casualty/crowd scale, and temporal currency.
3. **3-Agent Review Board (OSINT Evidence Specialist, Geopolitical Context Analyst, Senior Adjudication Chair)**: Whenever the Collector Agent and Veracity Auditor disagree on an item's classification, scale, or evidentiary threshold, the case is escalated to the 3-Agent Review Board for a formal deliberation and binding majority vote (`2-1` or `3-0`). Full agent-to-agent conversations and vote transcripts are preserved in `latest/bundle.json`.

---

## Active Country Dossiers (2026-12-06)

| Country | Threat Level | Dominant Unrest Type | Active Zones | Verified / Board-Reviewed | Dossier Files |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Ukraine** (`UKR`) | Tier 5 | Armed Conflict / War | 4 | 4 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 0 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Myanmar** (`MMR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/MMR.json) · [1-Page Brief](latest/countries/MMR.md) |
| **Myanmar** (`MMR`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/MMR.json) · [1-Page Brief](latest/countries/MMR.md) |
| **Sudan** (`SDN`) | Tier 5 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/SDN.json) · [1-Page Brief](latest/countries/SDN.md) |
| **Democratic Republic of the Congo** (`COD`) | Tier 5 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/COD.json) · [1-Page Brief](latest/countries/COD.md) |
| **Syria** (`SYR`) | Tier 5 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/SYR.json) · [1-Page Brief](latest/countries/SYR.md) |
| **Ukraine** (`UKR`) | Tier 5 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 5 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Lebanon** (`LBN`) | Tier 5 | Armed Conflict / War | 1 | 1 / 0 | [JSON](latest/countries/LBN.json) · [1-Page Brief](latest/countries/LBN.md) |
| **Russia** (`RUS`) | Tier 5 | Armed Conflict / War | 1 | 1 / 0 | [JSON](latest/countries/RUS.json) · [1-Page Brief](latest/countries/RUS.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Ethiopia** (`ETH`) | Tier 4 | Insurgency / Militia / Terror | 2 | 2 / 0 | [JSON](latest/countries/ETH.json) · [1-Page Brief](latest/countries/ETH.md) |
| **Haiti** (`HTI`) | Tier 4 | Insurgency / Militia / Terror | 2 | 2 / 0 | [JSON](latest/countries/HTI.json) · [1-Page Brief](latest/countries/HTI.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Mexico** (`MEX`) | Tier 4 | Insurgency / Militia / Terror | 2 | 2 / 0 | [JSON](latest/countries/MEX.json) · [1-Page Brief](latest/countries/MEX.md) |
| **Nigeria** (`NGA`) | Tier 4 | Insurgency / Militia / Terror | 2 | 2 / 0 | [JSON](latest/countries/NGA.json) · [1-Page Brief](latest/countries/NGA.md) |
| **Pakistan** (`PAK`) | Tier 4 | Insurgency / Militia / Terror | 2 | 2 / 0 | [JSON](latest/countries/PAK.json) · [1-Page Brief](latest/countries/PAK.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 4 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Yemen** (`YEM`) | Tier 4 | Border & Maritime Standoff | 2 | 2 / 0 | [JSON](latest/countries/YEM.json) · [1-Page Brief](latest/countries/YEM.md) |
| **Burkina Faso** (`BFA`) | Tier 4 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/BFA.json) · [1-Page Brief](latest/countries/BFA.md) |
| **Ecuador** (`ECU`) | Tier 4 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/ECU.json) · [1-Page Brief](latest/countries/ECU.md) |
| **Mali** (`MLI`) | Tier 4 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/MLI.json) · [1-Page Brief](latest/countries/MLI.md) |
| **Somalia** (`SOM`) | Tier 4 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/SOM.json) · [1-Page Brief](latest/countries/SOM.md) |
| **India** (`IND`) | Tier 3 | Insurgency / Militia / Terror | 3 | 3 / 0 | [JSON](latest/countries/IND.json) · [1-Page Brief](latest/countries/IND.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 3 | 3 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Brazil** (`BRA`) | Tier 3 | Insurgency / Militia / Terror | 2 | 2 / 0 | [JSON](latest/countries/BRA.json) · [1-Page Brief](latest/countries/BRA.md) |
| **France** (`FRA`) | Tier 3 | Protests & Civil Unrest | 2 | 2 / 1 | [JSON](latest/countries/FRA.json) · [1-Page Brief](latest/countries/FRA.md) |
| **Iran** (`IRN`) | Tier 3 | Insurgency / Militia / Terror | 2 | 2 / 0 | [JSON](latest/countries/IRN.json) · [1-Page Brief](latest/countries/IRN.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Israel & Palestinian Territories** (`ISR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/ISR.json) · [1-Page Brief](latest/countries/ISR.md) |
| **Kenya** (`KEN`) | Tier 3 | Protests & Civil Unrest | 2 | 2 / 1 | [JSON](latest/countries/KEN.json) · [1-Page Brief](latest/countries/KEN.md) |
| **Mozambique** (`MOZ`) | Tier 3 | Protests & Civil Unrest | 2 | 2 / 0 | [JSON](latest/countries/MOZ.json) · [1-Page Brief](latest/countries/MOZ.md) |
| **South Korea** (`KOR`) | Tier 3 | Border & Maritime Standoff | 2 | 2 / 0 | [JSON](latest/countries/KOR.json) · [1-Page Brief](latest/countries/KOR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 2 | 2 / 1 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Afghanistan** (`AFG`) | Tier 3 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/AFG.json) · [1-Page Brief](latest/countries/AFG.md) |
| **Argentina** (`ARG`) | Tier 3 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/ARG.json) · [1-Page Brief](latest/countries/ARG.md) |
| **Bangladesh** (`BGD`) | Tier 3 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/BGD.json) · [1-Page Brief](latest/countries/BGD.md) |
| **Bolivia** (`BOL`) | Tier 3 | Political Turmoil / State Crisis | 1 | 1 / 0 | [JSON](latest/countries/BOL.json) · [1-Page Brief](latest/countries/BOL.md) |
| **Colombia** (`COL`) | Tier 3 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/COL.json) · [1-Page Brief](latest/countries/COL.md) |
| **Georgia** (`GEO`) | Tier 3 | Political Turmoil / State Crisis | 1 | 1 / 0 | [JSON](latest/countries/GEO.json) · [1-Page Brief](latest/countries/GEO.md) |
| **Indonesia** (`IDN`) | Tier 3 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/IDN.json) · [1-Page Brief](latest/countries/IDN.md) |
| **Iraq** (`IRQ`) | Tier 3 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/IRQ.json) · [1-Page Brief](latest/countries/IRQ.md) |
| **Libya** (`LBY`) | Tier 3 | Political Turmoil / State Crisis | 1 | 1 / 0 | [JSON](latest/countries/LBY.json) · [1-Page Brief](latest/countries/LBY.md) |
| **Peru** (`PER`) | Tier 3 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/PER.json) · [1-Page Brief](latest/countries/PER.md) |
| **Philippines** (`PHL`) | Tier 3 | Border & Maritime Standoff | 1 | 1 / 1 | [JSON](latest/countries/PHL.json) · [1-Page Brief](latest/countries/PHL.md) |
| **Taiwan** (`TWN`) | Tier 3 | Border & Maritime Standoff | 1 | 1 / 0 | [JSON](latest/countries/TWN.json) · [1-Page Brief](latest/countries/TWN.md) |
| **Turkey** (`TUR`) | Tier 3 | Insurgency / Militia / Terror | 1 | 1 / 0 | [JSON](latest/countries/TUR.json) · [1-Page Brief](latest/countries/TUR.md) |
| **Ukraine** (`UKR`) | Tier 3 | Armed Conflict / War | 1 | 1 / 0 | [JSON](latest/countries/UKR.json) · [1-Page Brief](latest/countries/UKR.md) |
| **Venezuela** (`VEN`) | Tier 3 | Political Turmoil / State Crisis | 1 | 1 / 1 | [JSON](latest/countries/VEN.json) · [1-Page Brief](latest/countries/VEN.md) |
| **United States** (`USA`) | Tier 2 | Protests & Civil Unrest | 4 | 4 / 1 | [JSON](latest/countries/USA.json) · [1-Page Brief](latest/countries/USA.md) |
| **Canada** (`CAN`) | Tier 2 | Protests & Civil Unrest | 2 | 2 / 0 | [JSON](latest/countries/CAN.json) · [1-Page Brief](latest/countries/CAN.md) |
| **Australia** (`AUS`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/AUS.json) · [1-Page Brief](latest/countries/AUS.md) |
| **Germany** (`DEU`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/DEU.json) · [1-Page Brief](latest/countries/DEU.md) |
| **Greece** (`GRC`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/GRC.json) · [1-Page Brief](latest/countries/GRC.md) |
| **Italy** (`ITA`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/ITA.json) · [1-Page Brief](latest/countries/ITA.md) |
| **Serbia** (`SRB`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/SRB.json) · [1-Page Brief](latest/countries/SRB.md) |
| **South Africa** (`ZAF`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/ZAF.json) · [1-Page Brief](latest/countries/ZAF.md) |
| **Spain** (`ESP`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/ESP.json) · [1-Page Brief](latest/countries/ESP.md) |
| **United Kingdom** (`GBR`) | Tier 2 | Protests & Civil Unrest | 1 | 1 / 0 | [JSON](latest/countries/GBR.json) · [1-Page Brief](latest/countries/GBR.md) |

*(All remaining 211 monitored countries and territories have baseline dossiers available under [`latest/countries/`](latest/countries/).)*

---

## Publishing Daily Updates (Maintainers)

From the main God's Eye View workspace:

```bash
# 1. Run the daily multi-agent pipeline and export static batch files to public/conflict-feed/
npm run conflicts:export:run -- --all

# 2.Or export the current local database snapshot directly
npm run conflicts:export
```

## License & Attribution

Published by **Peppi Labs** (`info@peppi.ai`). Intended for open-source situational awareness and research visualization.
