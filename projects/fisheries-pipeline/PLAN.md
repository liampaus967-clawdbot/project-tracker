# State Fisheries Dataset Pipeline - Research & Plan

## Executive Summary

This document outlines a comprehensive approach to building a pipeline that:
1. Ingests state fisheries survey data (CSV, Excel, PDF)
2. Geocodes records to NHD waterbodies (lakes/rivers)
3. Calculates species-level statistics per waterbody
4. Produces enriched datasets for onWater/Paddleways apps

**Key Finding:** Existing crosswalk tools (LAGOS Lake Link, mwlaxeref R package) already solve ~70% of the geocoding problem for lakes.

---

## 1. Data Sources Research

### Tier 1: Best Open Data States (Prioritize These)

#### Minnesota DNR
- **Portal:** https://www.dnr.state.mn.us/lakefind/index.html (LakeFinder)
- **Data Format:** PDF reports (primary), web tables
- **Lake ID System:** DOW (Division of Waters) number - 6 digits: `CC-LLLL` (2-digit county + 4-digit sequential lake number)
- **Coverage:** 4,500+ lakes surveyed
- **Data Available:**
  - Fish species caught by gear type (gillnet, trapnet)
  - Length/weight data in histograms
  - CPUE (catch per unit effort)
  - Stocking history
- **Geocoding:** DOW numbers map to NHD via LAGOS/mwlaxeref crosswalks
- **Complexity:** MEDIUM (PDF extraction required, but excellent crosswalks exist)

#### Wisconsin DNR
- **Portal:** https://dnr.wisconsin.gov/topic/Fishing/reports
- **Open Data:** https://data-wi-dnr.opendata.arcgis.com/
- **Data Format:** PDF reports (comprehensive surveys), GIS layers
- **Lake ID System:** WBIC (Waterbody Identification Code) - 7 digits
- **Geocoding:** WBIC → NHD crosswalk exists in mwlaxeref package
- **Data Available:**
  - Comprehensive fishery surveys
  - Spring fyke netting results
  - Species composition, CPUE
- **Complexity:** MEDIUM (PDFs but well-structured, good crosswalks)

#### Michigan DNR
- **Portal:** https://www.michigan.gov/dnr/managing-resources/fisheries/status-of-the-fishery-resource-reports
- **Stocking Data:** https://www.dnr.state.mi.us/fishstock/
- **Stream Viewer:** https://www.mcgi.state.mi.us/fishpop/
- **Data Format:** PDF reports, web interface for stocking
- **Lake ID System:** Multiple - UNIQUE_ID and NEW_KEY (County-Lake format like `27-265`)
- **Geocoding:** Michigan → NHD crosswalk exists in mwlaxeref
- **Complexity:** MEDIUM-HIGH (dual ID systems, PDF parsing)

#### New York DEC
- **Portal:** https://dec.ny.gov/things-to-do/freshwater-fishing/fisheries-management-research
- **Data Format:** PDF reports organized by region (9 regions)
- **Lake ID System:** Appears to use GNIS names primarily
- **Geocoding:** Will need spatial matching or name matching
- **Complexity:** HIGH (regional structure, less standardized IDs)

#### Pennsylvania PFBC
- **Portal:** https://www.pa.gov/agencies/fishandboat/fishing/where-to-fish/biologist-reports
- **GIS Data:** https://www.pasda.psu.edu/ (PASDA)
- **Data Format:** PDF biologist reports, GIS access points
- **Complexity:** MEDIUM-HIGH (PDF-based, decent GIS infrastructure)

### Common Data Fields Across States
| Field | MN | WI | MI | NY | PA |
|-------|----|----|----|----|-----|
| Lake/Water Name | ✓ | ✓ | ✓ | ✓ | ✓ |
| State Lake ID | DOW | WBIC | Multiple | - | - |
| County | ✓ | ✓ | ✓ | ✓ | ✓ |
| Lat/Lon | Sometimes | Sometimes | Rarely | Rarely | Via GIS |
| Species | ✓ | ✓ | ✓ | ✓ | ✓ |
| Length Data | ✓ | ✓ | ✓ | ✓ | ✓ |
| Weight Data | ✓ | Sometimes | ✓ | ✓ | ✓ |
| CPUE | ✓ | ✓ | ✓ | Sometimes | Sometimes |
| Survey Date | ✓ | ✓ | ✓ | ✓ | ✓ |
| Gear Type | ✓ | ✓ | ✓ | ✓ | ✓ |

---

## 2. NHD Geocoding Approach

### NHDPlusV2 vs NHD High Resolution

| Aspect | NHDPlusV2 | NHD High-Res (HR) |
|--------|-----------|-------------------|
| Scale | 1:100,000 | 1:24,000 or better |
| Flowlines | ~3 million | ~27 million |
| Best For | Regional/national analysis | Local detail, small waterbodies |
| Lake Coverage | Good for larger lakes | Better for small ponds |
| Crosswalks | More existing tools | Fewer crosswalks available |
| Recommendation | **Start here** | Use for small lakes that don't match |

**Recommendation:** Use NHDPlusV2 as primary (better crosswalk support), fall back to NHD HR for unmatched small waterbodies.

### Key NHD Identifiers

| Identifier | Description | Format | Use |
|------------|-------------|--------|-----|
| **COMID** | Common Identifier | Integer | Primary key for NHDPlus features |
| **Permanent_Identifier** | Unique GUID | UUID | Links to NHD HR |
| **GNIS_ID** | Geographic Names ID | Integer | Links to USGS GNIS database |
| **GNIS_NAME** | Official lake name | String | Name matching |
| **REACHCODE** | 14-digit code | String | HUC8 + sequence number |

### Geocoding Strategy (Priority Order)

1. **Direct ID Crosswalk** (Best)
   - Use mwlaxeref R package or LAGOS Lake Link
   - State lake ID (DOW/WBIC) → NHD COMID
   - Expected match rate: 70-85% for surveyed lakes

2. **Spatial Join with Coordinates** (Good)
   - If lat/lon provided in survey data
   - Point-in-polygon test against NHDWaterbody
   - Buffer for near-misses (rivers, shoreline points)

3. **Name + Location Matching** (Fallback)
   - Fuzzy match lake name to GNIS_NAME
   - Filter by county/HUC8 to reduce false positives
   - Manual review queue for ambiguous matches

4. **Manual Curation** (Last Resort)
   - Build a state-specific crosswalk table
   - One-time effort per state, then reusable

### Critical Crosswalk Resources

1. **mwlaxeref R Package** (CRAN)
   - https://cran.r-project.org/web/packages/mwlaxeref/
   - Crosswalks: NHDHR, NHDPlusV2 COMID, LAGOS, state IDs
   - States: WI, MI, MN and growing
   - Functions: `wi_to_nhdhr()`, `local_to_lagos()`, etc.

2. **LAGOS Lake Link**
   - https://cont-limno.github.io/LAGOS_Lake_Link/
   - Links: NLA, LAGOS-US, NHDPlusV2, GNIS, WQP
   - Covers: CONUS lakes > 1 hectare
   - Data model includes lake_link crosswalk table

3. **nhdplusTools R Package**
   - For NHD data access and navigation
   - `get_nhdplus()`, `discover_nhdplus_id()`
   - Useful for rivers/streams geocoding

---

## 3. Statistics Pipeline Design

### Recommended Tech Stack

```
┌─────────────────────────────────────────────────────────┐
│                    Data Ingestion                        │
├─────────────────────────────────────────────────────────┤
│  PDF → Camelot/Tabula → pandas                          │
│  CSV/Excel → pandas directly                            │
│  APIs → requests → pandas                               │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│              Normalization & Cleaning                    │
├─────────────────────────────────────────────────────────┤
│  Species: ITIS TSN or FishBase ID                       │
│  Lake IDs: State ID → NHD COMID crosswalk               │
│  Units: Standardize to metric                           │
│  Dates: ISO 8601                                        │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│              Storage & Processing                        │
├─────────────────────────────────────────────────────────┤
│  DuckDB (recommended) - fast analytics, parquet export  │
│  OR PostGIS if spatial ops needed                       │
│  OR SQLite for simplicity                               │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│             Statistics Calculation                       │
├─────────────────────────────────────────────────────────┤
│  Per-species-per-waterbody aggregations                 │
│  State-level baselines for relative metrics             │
│  Temporal trends (if multi-year data)                   │
└─────────────────────────────────────────────────────────┘
```

### PDF Extraction Tools

| Tool | Best For | Python Package |
|------|----------|----------------|
| **Camelot** | Tables with clear borders | `camelot-py` |
| **Tabula** | General table extraction | `tabula-py` |
| **pdfplumber** | Complex layouts | `pdfplumber` |
| **PyMuPDF** | Text + structure | `pymupdf` |

**Recommended approach:**
1. Start with Camelot (lattice mode) for structured tables
2. Fall back to Tabula for borderless tables
3. Use LLM (Claude) for complex/inconsistent PDFs

### Species Name Normalization

**Primary Reference:** ITIS (Integrated Taxonomic Information System)
- https://www.itis.gov/
- Provides TSN (Taxonomic Serial Number) as unique ID
- API available for lookups

**Fish-Specific:** FishBase
- https://www.fishbase.org/
- rfishbase R package for lookups
- Includes common names, scientific names, synonyms

**Normalization Workflow:**
```python
# Example mapping table
species_map = {
    # Common variations → Standard name
    "largemouth bass": "Micropterus salmoides",
    "largemouth": "Micropterus salmoides",
    "LMB": "Micropterus salmoides",
    "bucketmouth": "Micropterus salmoides",  # slang
    
    "walleye": "Sander vitreus",
    "wall-eye": "Sander vitreus",
    "yellow pike": "Sander vitreus",  # regional name
}
```

**Suggested Fields:**
- `species_common` - Standardized common name
- `species_scientific` - Binomial (genus + species)
- `species_itis_tsn` - ITIS identifier (integer)
- `species_original` - Raw name from source data

### "Relative to State" Abundance Metrics

**Approach 1: Percentile Ranking**
```sql
-- Calculate where this lake's CPUE ranks within the state
SELECT 
    lake_id,
    species,
    cpue,
    PERCENT_RANK() OVER (
        PARTITION BY state, species 
        ORDER BY cpue
    ) as state_percentile
FROM fish_surveys
```

**Approach 2: Z-Score Normalization**
```sql
-- How many standard deviations from state mean
WITH state_stats AS (
    SELECT state, species, AVG(cpue) as mean_cpue, STDDEV(cpue) as std_cpue
    FROM fish_surveys
    GROUP BY state, species
)
SELECT 
    f.lake_id,
    f.species,
    f.cpue,
    (f.cpue - s.mean_cpue) / NULLIF(s.std_cpue, 0) as cpue_z_score
FROM fish_surveys f
JOIN state_stats s ON f.state = s.state AND f.species = s.species
```

**Approach 3: Categorical Rating**
```
Excellent: > 90th percentile
Good: 70th - 90th percentile  
Average: 30th - 70th percentile
Below Average: 10th - 30th percentile
Poor: < 10th percentile
```

---

## 4. Workflow Architecture

### Pipeline Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                         INGESTION LAYER                               │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐          │
│   │   PDF   │    │   CSV   │    │  Excel  │    │   API   │          │
│   └────┬────┘    └────┬────┘    └────┬────┘    └────┬────┘          │
│        │              │              │              │                 │
│        ▼              ▼              ▼              ▼                 │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │              state_raw_fisheries_data/                       │    │
│   │    {state}/{year}/{source}/{file}.parquet                    │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      NORMALIZATION LAYER                              │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐  │
│   │ Species Mapping │    │  ID Crosswalks  │    │  Unit Conversion│  │
│   │ (ITIS/FishBase) │    │   (mwlaxeref)   │    │  (to metric)    │  │
│   └────────┬────────┘    └────────┬────────┘    └────────┬────────┘  │
│            │                      │                      │            │
│            └──────────────────────┼──────────────────────┘            │
│                                   ▼                                   │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │                 normalized_fisheries_data/                   │    │
│   │     Schema: survey_id, lake_comid, species_tsn, length_mm,   │    │
│   │             weight_g, cpue, survey_date, gear_type, state    │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                       GEOCODING LAYER                                 │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐    │
│   │ Crosswalk    │   │   Spatial    │   │   Name + County      │    │
│   │ DOW→COMID    │──▶│   Point-in   │──▶│   Fuzzy Match        │    │
│   │ WBIC→COMID   │   │   Polygon    │   │   (manual queue)     │    │
│   └──────────────┘   └──────────────┘   └──────────────────────┘    │
│                                                                       │
│   Output: Every record tagged with NHD COMID (or flagged unmatched)  │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                     STATISTICS LAYER                                  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Per-Waterbody Stats:                                               │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ SELECT                                                       │    │
│   │   comid, species_tsn,                                       │    │
│   │   COUNT(*) as fish_count,                                   │    │
│   │   AVG(length_mm) as avg_length,                             │    │
│   │   MIN(length_mm) as min_length,                             │    │
│   │   MAX(length_mm) as max_length,                             │    │
│   │   STDDEV(length_mm) as std_length,                          │    │
│   │   AVG(weight_g) as avg_weight,                              │    │
│   │   SUM(cpue) as total_cpue                                   │    │
│   │ FROM normalized_data                                         │    │
│   │ GROUP BY comid, species_tsn                                 │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
│   State Baseline Stats:                                              │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ - State-wide percentiles per species                         │    │
│   │ - State-wide mean/median CPUE per species                   │    │
│   │ - Used for relative abundance calculations                  │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        OUTPUT LAYER                                   │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   waterbody_species_stats.parquet                                    │
│   ┌─────────────────────────────────────────────────────────────┐    │
│   │ Schema:                                                      │    │
│   │   comid: int64                                              │    │
│   │   nhd_name: string                                          │    │
│   │   state: string                                             │    │
│   │   species_tsn: int32                                        │    │
│   │   species_common: string                                    │    │
│   │   species_scientific: string                                │    │
│   │   fish_count: int32                                         │    │
│   │   avg_length_mm: float32                                    │    │
│   │   max_length_mm: float32                                    │    │
│   │   avg_weight_g: float32                                     │    │
│   │   total_cpue: float32                                       │    │
│   │   state_cpue_percentile: float32                            │    │
│   │   abundance_rating: string (Excellent/Good/Average/etc.)    │    │
│   │   last_survey_date: date                                    │    │
│   │   survey_count: int16                                       │    │
│   └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### Per-State Processing Steps

**Phase 1: Discovery & Mapping (1-2 days per state)**
1. Identify all data sources (portal URLs, report locations)
2. Download sample data (5-10 PDFs, any available CSVs)
3. Document schema/fields present
4. Check crosswalk coverage (what % of lake IDs match NHD?)

**Phase 2: Ingestion Development (2-5 days per state)**
1. Build PDF parser (if needed) - state-specific templates
2. Build CSV/Excel loaders
3. Test extraction accuracy (manual spot-check)
4. Create raw → normalized transformation

**Phase 3: Geocoding (1-2 days per state)**
1. Apply crosswalk (mwlaxeref or custom)
2. Spatial fallback for unmatched
3. Build manual curation queue for stragglers
4. Validate: spot-check that COMIDs make sense

**Phase 4: Statistics & Output (1 day per state)**
1. Run aggregation queries
2. Calculate state baselines
3. Generate percentile/rating fields
4. Export to final format

---

## 5. Complexity Estimates

| State | Data Format | Crosswalk Support | Estimated Effort | Priority |
|-------|-------------|-------------------|------------------|----------|
| **Minnesota** | PDF + web | Excellent (DOW→COMID) | 5-7 days | HIGH |
| **Wisconsin** | PDF + GIS | Excellent (WBIC→COMID) | 5-7 days | HIGH |
| **Michigan** | PDF + web | Good (dual ID system) | 7-10 days | HIGH |
| **New York** | PDF (regional) | Limited (name match) | 10-14 days | MEDIUM |
| **Pennsylvania** | PDF | Limited | 10-14 days | MEDIUM |

### Risk Factors

1. **PDF Variability** - Each state (sometimes each region) uses different PDF templates
2. **Historical Data** - Older surveys may have inconsistent formats
3. **Rivers vs Lakes** - River surveys need different geocoding (linear referencing)
4. **Data Gaps** - Not all lakes have surveys; some surveys are decades old

---

## 6. Recommendations

### Start With
1. **Wisconsin or Minnesota** - Best combination of data availability and crosswalk support
2. Build the core pipeline with one state, then generalize

### Tech Stack Recommendation
```
Python 3.11+
├── pandas, polars (data manipulation)
├── camelot-py, tabula-py (PDF extraction)
├── duckdb (storage + analytics)
├── requests (API calls)
└── fuzzywuzzy or rapidfuzz (name matching)

R (optional, for crosswalks)
├── mwlaxeref (state → NHD crosswalks)
├── nhdplusTools (NHD data access)
└── rfishbase (species validation)
```

### MVP Definition
- 1 state fully processed (recommend Wisconsin)
- 100+ waterbodies with species stats
- NHD COMID linkage for all
- Basic abundance ratings (state percentiles)
- Parquet output ready for app integration

### Future Enhancements
- Historical trend analysis (multi-year surveys)
- Trophy fish predictions (based on max sizes)
- Seasonal patterns (if spring/fall survey data available)
- Integration with stocking data

---

## Appendix: Key URLs

### Data Sources
- MN LakeFinder: https://www.dnr.state.mn.us/lakefind/index.html
- WI Survey Reports: https://dnr.wisconsin.gov/topic/Fishing/reports
- WI Open Data: https://data-wi-dnr.opendata.arcgis.com/
- MI Fishery Reports: https://www.michigan.gov/dnr/managing-resources/fisheries/status-of-the-fishery-resource-reports
- NY DEC Fisheries: https://dec.ny.gov/things-to-do/freshwater-fishing/fisheries-management-research

### Crosswalk Tools
- mwlaxeref: https://cran.r-project.org/web/packages/mwlaxeref/
- LAGOS Lake Link: https://cont-limno.github.io/LAGOS_Lake_Link/
- nhdplusTools: https://cran.r-project.org/web/packages/nhdplusTools/

### Reference Data
- NHD Download: https://www.usgs.gov/national-hydrography/access-national-hydrography-products
- ITIS: https://www.itis.gov/
- FishBase: https://www.fishbase.org/
