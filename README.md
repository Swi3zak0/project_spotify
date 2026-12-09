# Spotify Lakehouse & BI Analytics (Databricks Medallion Architecture)

End-to-end data engineering and analytics project built on **Databricks** and **AWS S3** using the **Medallion Architecture (Bronze → Silver → Gold)**, automated via **Databricks Jobs** with conditional execution (`If/else` driven by `ETag` change detection and `dbutils.jobs.taskValues`), and visualized in a multi-page **Databricks Dashboard**.

---

## Architecture Overview

The pipeline ingests raw mess Spotify track data from **AWS S3**, processes it incrementally across Medallion layers in **Unity Catalog** (`workspace.project_spotify`), tracks pipeline health and row deltas, and serves curated analytical tables to an interactive dashboard.

```text
[ AWS S3 Raw Source ]
        │
        ▼  (ETag check)
[ Databricks Job (If / Else) ]
        │
        ├──► [ 01_ingest_bronze ] ──► [ 02_ingest_silver ] ──► [ 03_ingest_gold ]
                    │                           │                        │
                    ▼                           ▼                        ▼
              Bronze Layer                Silver Layer               Gold Layer
                                                                         │
                                                                         ▼
                                                             [ Databricks Dashboard ]
                                                             ├── Hit Formula & Sound
                                                             └── Data Quality & Pipeline
```

---

## Medallion Layers & Data Model

All reporting widgets read exclusively from the **Gold** layer to ensure clear separation of concerns, predictable query performance, and portfolio-grade production readiness:

* **Bronze Layer:** Captures raw source records from S3 along with ingestion metadata.
* **Silver Layer (`silver_spotify`):** Cleans and standardizes track attributes, parses artist arrays (`artists_array`, `primary_artist`, `artist_count`), converts durations (`duration_min`), maps musical attributes (`key_name`, `mode_name`), and preserves audio features (`danceability`, `energy`, `valence`, `tempo`, `acousticness`, `instrumentalness`, `liveness`, `speechiness`, `loudness`).
* **Gold Layer (`workspace.project_spotify.gold_*`):** Curated, business-ready tables powering dashboard pages and operational monitoring:
  * `gold_genre_summary` — Genre-level popularity and catalog aggregations
  * `gold_kpis` - Catalog-level summary KPIs
  * `gold_top_artists` — Artist performance metrics
  * `gold_track_archetypes` — Track archetype distributions and popularity benchmarks
  * `gold_musical_keys` — Popularity breakdown by musical key and mode
  * `gold_duration_buckets` — Song duration vs. popularity analysis
  * `gold_top_tracks` — Top ranked tracks for featured track callouts and rankings
  * `gold_pipeline_metrics` — Operational health and incremental delta tracking (`OFFSET` logic)

---

## Databricks Job & Orchestration

Workflow orchestration is handled in **Databricks Jobs** so transformations only run when source data in AWS S3 has actually changed:

1. **S3 `ETag` Check & Task Values:** A check task inspects the source object `ETag` in AWS S3 and sets the `data_updated` flag via `dbutils.jobs.taskValues`.
2. **Conditional Branching (`If/else`):** Downstream Bronze, Silver, and Gold tasks execute conditionally based on `data_updated`, avoiding unnecessary compute when no new data is present.
3. **Observability & Delta Tracking:** Pipeline runs and row deltas (`new_silver_rows`) are tracked and surfaced in the **Data Quality & Pipeline** view.

```text
[ Check S3 ETag ] ──(sets taskValue: data_updated)──► [ If / Else Condition ]
                                                              │
                                    ┌─────────────────────────┴─────────────────────────┐
                                    ▼ (true)                                            ▼ (false)
                        [ Bronze -> Silver -> Gold ]                             [ Skip / End Run ]
```

### Job Screenshot

![Databricks Job Workflow](assets/databricks_job.png)

---

## Databricks Dashboard

The dashboard is organized into two dedicated views:

1. **Hit Formula & Sound:**
   * KPI summary counters and genre/archetype breakdowns (`Track Share by Archetype`, `Archetype to popularity`, `Mood Matrix`)
   * Audio feature and musical structure visuals (*Energy vs Danceability*, *Popularity by key and mode*, *Song duration vs Popularity*)
   * Top artists ranking (`TOP 20 Artists`), **Top 5 Tracks**, and dynamic `@`-referenced summary / `#1 Track` text callouts
2. **Data Quality & Pipeline:**
   * Pipeline run health, freshness, and incremental row delta metrics (`new_silver_rows`)

### Dashboard Previews
**Hit Formula & Sound**
![Hit Formula & Sound](assets/hit_formula_sound_1.png)
![Hit Formula & Sound](assets/hit_formula_sound_2.png)
![Hit Formula & Sound](assets/hit_formula_sound_3.png)
![Hit Formula & Sound](assets/hit_formula_sound_4.png)
![Hit Formula & Sound](assets/hit_formula_sound_5.png)
**Data Quality & Pipeline**
![Data Quality & Pipeline](assets/data_quality_pipeline.png)

---
## Dataset

The base dataset comes from **Kaggle** ([Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)). First, I intentionally injected synthetic data quality issues into the file using `scripts/spotify_dataset_kaggle_mess.ipynb` to create a tougher test case, then uploaded to an **AWS S3** bucket

- **Source:** Kaggle Spotify Tracks Dataset (`dataset.csv`)
- **Synthetic Data Quality Injections (`spotify_dataset_kaggle_mess.ipynb`):**
  - ~2% duplicate rows
  - ~1% `NaN` values across `artists`, `track_name`, and `popularity`
  - ~5% broken string formatting in `track_genre` (leading/trailing spaces and uppercase)
  - ~0.5% invalid values (`duration_ms = -1000` and `popularity = 150`)
- **AWS S3 Location:** `s3://databricks-training-swi3zak0/spotify_dataset_kaggle_mess.csv`, ingested via `notebooks/00_ingest_configuration.py` and `notebooks/01_ingest_bronze.py`
---

## Tech Stack

* **Compute & Lakehouse:** Databricks, Apache Spark (PySpark & Spark SQL), Delta Lake, Unity Catalog
* **Cloud Storage:** AWS S3
* **Orchestration:** Databricks Jobs (`dbutils.jobs.taskValues`, conditional `If/else` workflows)
* **BI & Visualization:** Databricks Dashboard

---

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_ingest_bronze.py
│   ├── 02_transform_silver.py
│   └── 03_transform_gold.py
├── sql/
│   └── duration_impact.sql
│   └── dynamic_text.sql
│   └── keys_heatmap.sql
│   └── kpi_overview.sql
│   └── latest_pipeline_run.sql
│   └── mood_matrix.sql
│   └── pipeline_health.sql
│   └── top_artists.sql
│   └── top_genre.sql
│   └── track_archetypes.sql
├── dashboard/
│   └── spotify_analytics.lvdash.json
├── assets/
│   ├── hit_formula_sound_1.png
│   ├── hit_formula_sound_2.png
│   └── hit_formula_sound_3.png
│   └── hit_formula_sound_4.png
│   └── hit_formula_sound_5.png
│   └── data_quality_pipeline.png
│   └── databricks_job.png
└── README.md
```

---

## How to Run

1. Configure AWS S3 access and Unity Catalog schema (`workspace.project_spotify`) in your Databricks workspace.
2. Import the notebooks from `notebooks/` and create a **Databricks Job** wired with the `ETag` check (`data_updated` task value) and conditional `If/else` branching.
3. Run the job to populate Bronze, Silver, and Gold tables.
4. Import `dashboard/spotify_analytics.lvdash.json` into **Databricks Dashboards**, connect it to your SQL warehouse, and refresh the views.

## 👤 Autor

- [@Patrycjusz Siwek](https://github.com/Swi3zak0)
