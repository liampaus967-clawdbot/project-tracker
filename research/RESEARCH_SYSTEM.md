# Sandy's Research System 🔬

## Overview
Automated research system that spawns parallel agents to discover new geospatial tech, outdoor recreation innovations, datasets, and competitor movements.

## Research Domains

### 1. Geospatial Tech
- **Keywords:** GIS, geospatial, mapbox, maplibre, vector tiles, PMTiles
- **Monitor:** @mapbox, @feltmaps, @protomaps, GeoWeek News
- **Goal:** Find new mapping techniques, libraries, visualization approaches

### 2. Outdoor Recreation / Fishing Tech
- **Keywords:** fishing app, angling technology, outdoor recreation
- **Competitors:** onX Fish, Fishbrain, Navionics, FishAngler
- **Goal:** Track competitor features, market trends, user needs

### 3. Hydrology & Water Data
- **Keywords:** NHD, hydrography, water quality, USGS, stream data
- **Sources:** USGS, EPA, NOAA, state DNR portals
- **Goal:** Find new datasets, data updates, processing techniques

### 4. Mapping Tools & Libraries
- **Keywords:** Mapbox GL JS, MapLibre, deck.gl, tippecanoe
- **Goal:** Track new releases, features, performance improvements

### 5. Open Data Sources
- **Portals:** data.gov, state GIS portals, ArcGIS Hub
- **Goal:** Discover new fisheries, hydrography, recreation datasets

## How It Works

```
┌─────────────────────────────────────────────────────┐
│              DAILY RESEARCH CRON (7 AM)             │
├─────────────────────────────────────────────────────┤
│                                                     │
│  sessions_spawn (5 parallel agents):                │
│  ├── Agent 1: Geospatial tech news                 │
│  ├── Agent 2: Outdoor/fishing industry             │
│  ├── Agent 3: Hydrology data updates               │
│  ├── Agent 4: Mapping tools/libraries              │
│  └── Agent 5: Open data portals                    │
│                                                     │
│  Each agent:                                        │
│  1. Web search for recent news (past 7 days)       │
│  2. Check key sites for updates                    │
│  3. Summarize findings                             │
│                                                     │
└─────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│              RESEARCH DIGEST                        │
├─────────────────────────────────────────────────────┤
│  📊 Aggregated findings from all agents            │
│  🔥 Hot items (time-sensitive or high-impact)      │
│  💡 Suggested experiments/actions                  │
│  📅 Delivered to Discord                           │
└─────────────────────────────────────────────────────┘
```

## Manual Research Trigger

To run research on-demand:
```
"Sandy, run a research scan on [topic]"
```

## Output Format

Weekly digest includes:
- **🆕 New Tools/Libraries** — What's new in the geospatial world
- **📊 Dataset Updates** — New or updated public datasets
- **🏢 Competitor Watch** — What onX, Fishbrain, etc. are doing
- **📈 Trends** — Emerging patterns in outdoor rec tech
- **💡 Action Items** — Suggested experiments for Sandy/Liam
