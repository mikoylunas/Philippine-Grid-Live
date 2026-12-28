# Philippine Grid Live

A lightweight, single-file interactive map of the **60 Hz** Philippine electricity grid across **Luzon**, **Visayas**, and **Mindanao**, inspired by [fiftyhertz.uk](https://fiftyhertz.uk/).

**Live Site (once GitHub Pages is enabled):** `https://mikoylunas.github.io/Philippine-Grid-Live/`

## Features

- **47 Major Philippine Power Stations** plotted at their real locations — from GNPower Dinginin (1,336 MW), Ilijan LNG, and Kalayaan Pumped Storage in Luzon to Unified Leyte Geothermal (709 MW) and the Agus Hydro complex in Mindanao. Click any plant to inspect modeled output, capacity factor, operator, and roughly how many Filipinos it powers.
- **Animated Archipelago Transmission & Undersea HVDC Corridors** — visualizes high-voltage 500 kV / 230 kV / 138 kV corridors alongside the **Leyte–Luzon (440 MW)** and **Mindanao–Visayas MVIP (450 MW)** 350 kV submarine HVDC interconnectors.
- **Fuel Mix Filters & Shareable URL State** — filter the map by Coal, Natural Gas, Geothermal, Hydro, Solar, Wind, Biomass, Oil, or Battery (`?fuel=<source>#view=<zoom>/<lat>/<lng>`), with live Clean Share % and carbon intensity (`gCO₂/kWh`).
- **NGCP-Style Reserve & Alert Indicator** — tracks system and per-grid demand, available capacity, reserve margins, and Normal / Yellow / Red alert status across Luzon, Visayas, and Mindanao.
- **24-Hour Replay Scrubber** — scrub across a full day in Philippine Time (PHT) or press `Space` to watch midday solar surges, sunset ramps, and evening peaks.
- **Editorial Light & Dark Mode** — crisp newsroom light aesthetic by default with a one-click Light/Dark basemap toggle (`L`).

## Data Transparency

Because official real-time feeds from IEMOP (WESM) and NGCP are not exposed via open browser APIs, **Philippine Grid Live** clearly separates live measurements from calibrated modeling:

| Layer | Source | Kind |
| --- | --- | --- |
| **Solar & Wind Weather** | [Open-Meteo](https://open-meteo.com/) live irradiance (`W/m²`) & 100 m wind across 5 PH hubs | **Measured Live** |
| **Plants, Mix & HVDC** | DOE List of Existing Power Plants, IEMOP WESM regional shares, NGCP grid specs | **Official Baseline** |
| **24h Dispatch & Flow** | Merit-order diurnal dispatch, animated DC-flow corridor particles, 60 Hz heartbeat | **Modeled** |

## Running Locally

No build step or backend server is required. Download or clone the repository and open `index.html` directly in any modern browser.

*Not affiliated with NGCP, IEMOP, or the Department of Energy (DOE).*
