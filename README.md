# 🗂️ Project Tracker

Kanban-style project tracking for onWater R&D initiatives.

**Owner:** Liam (Head of GIS & Mapping)  
**CTO:** Sandy 🐕

---

## 📋 Board

### 🔴 Backlog
Projects planned but not yet started.

| Project | Priority | Est. Effort |
|---------|----------|-------------|
| - | - | - |

### 🟡 In Progress
Currently being worked on.

| Project | Started | Assigned | Notes |
|---------|---------|----------|-------|
| [State Fisheries Data Pipeline](#1) | 2026-01-28 | Sandy | Research complete, ready to build |

### 🟢 Done
Completed projects.

| Project | Completed | Outcome |
|---------|-----------|---------|
| [Light Basemap (onX Fish Style)](https://github.com/liampaus967-clawdbot/Portfolio-Site) | 2026-01-28 | Deployed to sandbox |

---

## 🐟 Active Projects

### State Fisheries Data Pipeline
**Status:** 🟡 In Progress  
**Issue:** [#1](https://github.com/liampaus967-clawdbot/project-tracker/issues/1)

**Goal:** Build a pipeline to ingest state fisheries survey data, geocode to NHD waterbodies, and calculate species statistics.

**Phases:**
- [x] Research data sources & crosswalks
- [ ] Set up WI pilot pipeline
- [ ] PDF extraction (Camelot/Tabula)
- [ ] Species normalization (ITIS)
- [ ] NHD geocoding (mwlaxeref)
- [ ] Statistics aggregation
- [ ] Output to Parquet

**Key Resources:**
- [Full Research Plan](https://github.com/liampaus967-clawdbot/project-tracker/blob/main/projects/fisheries-pipeline/PLAN.md)
- [mwlaxeref R package](https://cran.r-project.org/web/packages/mwlaxeref/)
- [LAGOS Lake Link](https://cont-limno.github.io/LAGOS_Lake_Link/)

---

## 🏷️ Labels

| Label | Description |
|-------|-------------|
| `priority:high` | Critical path, do first |
| `priority:medium` | Important but not blocking |
| `priority:low` | Nice to have |
| `type:research` | Investigation/exploration |
| `type:build` | Implementation work |
| `type:data` | Data acquisition/processing |
| `state:backlog` | Not yet started |
| `state:in-progress` | Currently active |
| `state:blocked` | Waiting on something |
| `state:done` | Completed |

---

## 📁 Project Structure

```
project-tracker/
├── README.md           # This file (kanban board)
├── projects/
│   ├── fisheries-pipeline/
│   │   ├── PLAN.md     # Detailed research & plan
│   │   ├── data/       # Raw data samples
│   │   └── src/        # Pipeline code
│   └── {future-project}/
└── docs/
    └── resources.md    # Useful links & references
```

---

*Last updated: 2026-01-28*
