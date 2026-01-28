# 🛶 National River Router — Project Plan

**Project:** Paddleways River Route Planner
**Owner:** Liam (Product & GIS Lead) + Sandy (Engineering)
**Created:** 2026-01-28
**Status:** Planning

---

## Vision

Build a production-grade river routing engine that lets paddlers select a put-in and take-out anywhere in the US and instantly receive a routed path along the hydrological network with real-time float time estimates. Google Maps for water.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND                                │
│  Mapbox GL JS · Click-to-route · Elevation profile · Stats     │
│  Vector tile river layer · Shareable route URLs                 │
└────────────────────────┬────────────────────────────────────────┘
                         │ REST API
┌────────────────────────▼────────────────────────────────────────┐
│                       ROUTING API                               │
│  FastAPI (Python) or Actix (Rust)                               │
│  ┌──────────┐  ┌───────────┐  ┌──────────────┐                │
│  │ Snap     │  │ A* Router │  │ Stats Calc   │                │
│  │ Endpoint │  │ (in-mem   │  │ (dist, time, │                │
│  │ (R-tree) │  │  graph)   │  │  elev, NWM)  │                │
│  └──────────┘  └───────────┘  └──────────────┘                │
└─────┬──────────────┬──────────────────┬─────────────────────────┘
      │              │                  │
┌─────▼──────┐ ┌─────▼──────┐  ┌───────▼────────┐
│  PostGIS   │ │  Graph     │  │  NWM Cache     │
│  NHDPlus   │ │  Binary    │  │  Redis/SQLite  │
│  V2 Data   │ │  (~500 MB  │  │  (hourly       │
│            │ │   in RAM)  │  │   velocity)    │
└────────────┘ └────────────┘  └───────▲────────┘
                                       │
                               ┌───────┴────────┐
                               │  NWM Ingest    │
                               │  Cron (hourly) │
                               │  NOAA S3 →     │
                               │  parse NetCDF  │
                               └────────────────┘
```

---

## Data Sources

### NHDPlus Version 2.1 (Primary Network)
- **What:** National hydrological dataset — every stream, river, canal in the US
- **Reaches:** ~2.7 million flowlines (CONUS)
- **Key fields needed:**
  - `COMID` — unique reach identifier (links to NWM)
  - `FromNode` / `ToNode` — network topology for graph construction
  - `Hydroseq` / `LevelPathI` — stream ordering and path hierarchy
  - `SLOPE` — gradient per reach
  - `LengthKM` — reach length
  - `StreamOrde` — Strahler stream order
  - `MaxElevSmo` / `MinElevSmo` — smoothed elevation (cm)
  - `TotDASqKM` — total upstream drainage area
  - `GNIS_NAME` — official stream name
  - `FTYPE` / `FCODE` — feature type (stream, canal, pipeline, etc.)
  - `QAMA` through `QFMA` — mean monthly discharge (CFS)
  - `VAMA` through `VEMA` — mean monthly velocity (ft/s) via EROM
- **Source:** <https://www.epa.gov/waterdata/get-nhdplus-national-hydrography-dataset-plus-data>
- **Format:** File geodatabase per HUC2 region (21 regions)
- **Total download:** ~15-20 GB compressed
- **License:** Public domain (US Government)

### National Water Model (Real-Time Flow)
- **What:** NOAA's operational hydrological forecast model
- **Coverage:** All 2.7M NHDPlus V2 reaches (keyed by COMID)
- **Outputs we need:**
  - `streamflow` — discharge in CMS (cubic meters/second)
  - `velocity` — water velocity in m/s
  - `nudge` — data assimilation corrections
- **Update frequency:**
  - Analysis & Assimilation: hourly
  - Short-range forecast: hourly, 18-hour horizon
  - Medium-range forecast: every 6 hours, 10-day horizon
- **Source:** NOAA Open Data on AWS: `s3://noaa-nwm-pds/`
- **Format:** NetCDF4 (channel routing output)
- **Per-cycle size:** ~100-200 MB (channel_rt files)
- **License:** Public domain

### Supplementary Data (Phase 4+)
- **American Whitewater:** Rapid classifications, access points, hazards
- **USGS Stream Gages:** Ground-truth validation for NWM estimates (~10,000 stations)
- **Dam/barrier inventory:** National Inventory of Dams (USACE) for portage detection
- **Waterbody polygons:** NHD waterbodies for lake crossing routing

---

## Infrastructure Requirements

### Server — Routing API + Database
| Spec | MVP | Production |
|---|---|---|
| **vCPU** | 4 | 8 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 100 GB SSD | 200 GB NVMe |
| **OS** | Ubuntu 22.04+ | Ubuntu 22.04+ |
| **Est. cost** | ~$40/mo | ~$80-120/mo |

**Recommended providers:** Hetzner (best price/perf), DigitalOcean, or AWS Lightsail

### Software Stack
| Component | Technology | Purpose |
|---|---|---|
| **API framework** | FastAPI (Python) | REST API, async, fast prototyping |
| **Database** | PostgreSQL 16 + PostGIS 3.4 | Spatial queries, reach storage |
| **Graph engine** | NetworkX → custom adjacency list | In-memory routing |
| **Spatial index** | `scipy.spatial.cKDTree` or `rtree` | Point-to-reach snapping |
| **NWM parser** | `xarray` + `netCDF4` | Read NOAA NetCDF output |
| **Cache** | Redis or SQLite | NWM velocity cache per COMID |
| **Task scheduler** | `cron` or `celery-beat` | Hourly NWM ingest |
| **Tile generation** | `tippecanoe` | National river vector tileset |
| **Frontend** | Mapbox GL JS | Map display + interaction |
| **Deployment** | Docker + nginx + systemd | Production hosting |

### Accounts & Services Needed
| Service | Purpose | Cost |
|---|---|---|
| **Mapbox** | Map display + vector tile hosting | Existing account |
| **Server hosting** | Routing API + DB | ~$80-120/mo |
| **Domain (optional)** | `api.paddleways.com` or similar | ~$12/yr |
| **AWS account (free tier)** | Access NOAA S3 bucket for NWM | Free |
| **GitHub repo** | Source code | Existing |

---

## Phase Breakdown

### Phase 1 — National Static Router (Weeks 1-3)
**Goal:** Route between any two points on US rivers with float time estimates using historical average velocities.

**Week 1: Data Ingestion & Graph Build**
- [ ] Download all 21 NHDPlus V2 HUC2 regions
- [ ] Parse flowline geodatabases → extract needed fields
- [ ] Filter to navigable/floatable reaches (exclude pipelines, underground, tiny headwaters)
- [ ] Build national directed graph from FromNode/ToNode topology
- [ ] Serialize graph to binary format (pickle or custom)
- [ ] Validate: test connectivity, count components, verify known routes
- [ ] Load EROM velocity attributes per reach

**Week 2: Routing API**
- [ ] Set up FastAPI project structure
- [ ] `/health` — status endpoint
- [ ] `/snap` — snap lat/lng to nearest navigable reach (return COMID, snap point, distance)
- [ ] `/route` — accept put-in/take-out coords, return:
  - Route geometry (GeoJSON)
  - Total distance (mi/km)
  - Float time (using EROM mean annual velocity)
  - Elevation profile (start/end elev per reach)
  - Gradient (ft/mi)
  - Waterway names along route
  - Stream order range
- [ ] `/route?paddle_speed=X` — add paddle speed modifier
- [ ] Implement A* algorithm with haversine heuristic
- [ ] Build spatial index (cKDTree) for <10ms snapping
- [ ] Response time target: <500ms for cross-state routes

**Week 3: Frontend & National Tile Layer**
- [ ] Generate national river vector tileset with tippecanoe
- [ ] Upload to Mapbox as hosted tileset
- [ ] Build production frontend page:
  - Click put-in / take-out on map
  - Call routing API
  - Display route (highlighted on map)
  - Stats panel (distance, time, drop, gradient)
  - Elevation profile chart
  - Paddle speed slider
  - Clear / reset route
  - Stream order-based line widths (small creeks thin, big rivers thick)
- [ ] Mobile responsive layout
- [ ] Deploy API to server with nginx reverse proxy

**Phase 1 Deliverable:** Working national river router with EROM-based float times.

---

### Phase 2 — Real-Time NWM Integration (Weeks 4-5)
**Goal:** Float times reflect current river conditions, not just annual averages.

**Week 4: NWM Ingest Pipeline**
- [ ] Set up AWS CLI access to `s3://noaa-nwm-pds/`
- [ ] Build ingest script:
  - Download latest `channel_rt` NetCDF
  - Extract `streamflow` and `velocity` per COMID
  - Write to Redis/SQLite cache (keyed by COMID)
- [ ] Schedule hourly cron job
- [ ] Handle failures gracefully (retry, fallback to last good data)
- [ ] Monitor data freshness (alert if >3 hours stale)
- [ ] Storage: keep latest + 24 hours of history

**Week 5: API + Frontend Integration**
- [ ] Update `/route` to use real-time NWM velocity when available
- [ ] Fallback chain: NWM real-time → NWM last-24h → EROM seasonal → EROM annual
- [ ] Add to response:
  - Current flow conditions (CFS) per reach
  - "Conditions as of" timestamp
  - Comparison: "Today's float: 3h 12m (avg: 4h 05m)"
- [ ] Frontend: show current conditions badge
- [ ] Frontend: "conditions as of X hours ago" indicator
- [ ] Validate against USGS gage data for known rivers

**Phase 2 Deliverable:** Float times based on current river conditions updated hourly.

---

### Phase 3 — Production Hardening (Weeks 6-7)
**Goal:** Reliable, fast, production-ready service.

**Week 6: Performance & Reliability**
- [ ] Load testing (target: 50 concurrent route requests)
- [ ] Response caching (popular routes, TTL = 1 hour)
- [ ] Rate limiting (per IP and per API key)
- [ ] Error handling: graceful failures for disconnected networks, no-data reaches
- [ ] Logging: structured logs, request tracing
- [ ] Health monitoring: uptime check, NWM freshness alert
- [ ] API key authentication (for Paddleways app integration)

**Week 7: UX Polish**
- [ ] Shareable route URLs (`/route?from=LAT,LNG&to=LAT,LNG`)
- [ ] Route summary card (screenshot-friendly for social sharing)
- [ ] "Floatability" indicator per reach (is this stream actually floatable based on order + flow?)
- [ ] Improved elevation chart (hover to see position on map)
- [ ] Route turn-by-turn: "Put in on Winooski River → 4.2 mi → Joins Little River → 2.1 mi → Take out"
- [ ] Print-friendly route summary
- [ ] Mobile: touch-friendly put-in/take-out selection

**Phase 3 Deliverable:** Production-hardened API + polished frontend ready for user testing.

---

### Phase 4 — Advanced Features (Weeks 8+, Ongoing)
**Goal:** Best-in-class paddling trip planner.

**Planned features (prioritize based on user feedback):**

- [ ] **Portage detection** — Flag dams/barriers along route using National Inventory of Dams
- [ ] **Hazard warnings** — Rapids, low-head dams, strainers (integrate American Whitewater data)
- [ ] **Lake crossing routing** — Handle routes that cross lake/pond polygons (NHD waterbodies)
- [ ] **Seasonal recommendations** — "Best months to float this route" based on EROM monthly velocities
- [ ] **Multi-day trip planning** — Segment routes with suggested campsites
- [ ] **Weather overlay** — Wind, temperature, precipitation along route from NWM/weather APIs
- [ ] **Downstream / upstream toggle** — Support upstream paddling with reduced speed estimates
- [ ] **Shuttle planning** — Estimate drive time between put-in and take-out (Mapbox Directions API)
- [ ] **Saved trips** — User accounts, saved routes, trip history
- [ ] **Offline support** — Download route data for areas without cell service
- [ ] **Community data** — User-reported conditions, access point quality, photos
- [ ] **API for partners** — Public API for third-party integrations

---

## Risk Register

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| NHDPlus V2 topology gaps (disconnected reaches near dams/lakes) | Routes fail in some areas | Medium | Fallback to undirected routing; manual topology fixes for major rivers |
| NWM velocity inaccurate for small streams | Float times off for creeks | Medium | Validate against USGS gages; use EROM as sanity check; show confidence level |
| NOAA S3 outage / NWM delayed | Stale real-time data | Low | Graceful fallback to EROM; show "last updated" timestamp |
| 2.7M node graph too slow for routing | >1s response times | Low | A* with heuristic is fast; can partition by HUC4 if needed |
| Paddlers float non-navigable streams (order 1-2) | Bad experience | Medium | Filter by stream order ≥ 3 default; show "may not be navigable" warning |
| Server costs escalate with traffic | Budget pressure | Low | Caching + CDN; graph is in-memory so compute is cheap |

---

## Success Metrics

| Metric | Target |
|---|---|
| Route response time | <500ms (95th percentile) |
| National coverage | 100% of NHDPlus V2 navigable reaches |
| Float time accuracy | Within 20% of actual (validated against known float trips) |
| NWM data freshness | <2 hours old |
| Uptime | 99.5% |
| User engagement | TBD (routes planned per week) |

---

## Files & Locations

| Item | Location |
|---|---|
| Prototype code | `~/river-router/` |
| Prototype data | `~/river-router/data/` |
| Frontend prototype | `~/Portfolio-Site/src/pages/river-router.astro` |
| Client-side network JSON | `~/Portfolio-Site/public/data/river-network.json` |
| This plan | `~/project-tracker/projects/river-router/PROJECT_PLAN.md` |
| Production repo (TBD) | `github.com/liampaus967-clawdbot/river-router` |

---

## Pre-Build Checklist (Before Sandy Starts)

Before kicking off Phase 1, confirm:

- [ ] **Server provisioned** — Need a box with ≥8 GB RAM, 100 GB SSD, PostGIS installable
  - Current VPS (20 GB free) is tight for national data — may need a second box or upgrade
  - Recommendation: Hetzner CX32 (4 vCPU, 8 GB, 80 GB) = €7.50/mo for MVP
- [ ] **Decision: Same VPS or separate?** — Running on the current box risks filling disk. Separate server recommended.
- [ ] **GitHub repo created** — `river-router` repo for the backend API
- [ ] **Mapbox tileset budget** — National tileset upload will use Mapbox quota (check plan limits)
- [ ] **NHDPlus V2 download started** — 21 HUC2 region files, ~15-20 GB. Can pre-download to save build time.
- [ ] **Domain/subdomain for API** — Optional but cleaner than raw IP. Could be `api.liampaus.com/river` or similar.

---

*Last updated: 2026-01-28*
