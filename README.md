# NYPL Historical Restaurant Menus & Dish Pricing Archive (1851–2015)

> New York Public Library digitized historical restaurant menus, dish names, currencies, and prices across 160+ years — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,830,602-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,830,602` total rows, `29.6 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/nypl-historical-restaurant-menus/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `MenuItem.parquet` | 1,332,278 | 21.36 MB | [Download Parquet](https://github.com/open-data-benchmarks/nypl-historical-restaurant-menu |
| `Dish.parquet` | 422,039 | 6.34 MB | [Download Parquet](https://github.com/open-data-benchmarks/nypl-historical-restaurant-menu |
| `MenuPage.parquet` | 66,937 | 0.61 MB | [Download Parquet](https://github.com/open-data-benchmarks/nypl-historical-restaurant-menu |
| `Menu.parquet` | 9,348 | 1.30 MB | [Download Parquet](https://github.com/open-data-benchmarks/nypl-historical-restaurant-menu |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `MenuItem.parquet` | 1,332,278 | 21.36 MB | id, menu_page_id, price, high_price, dish_id |
| `Dish.parquet` | 422,039 | 6.34 MB | id, name, description, menus_appeared, times_appeared |
| `MenuPage.parquet` | 66,937 | 0.61 MB | id, menu_id, page_number, image_id, full_height |
| `Menu.parquet` | 9,348 | 1.30 MB | id,name,sponsor,event,venue,place,physical_description,occasion,notes,call_number,keywords |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/nypl-historical-restaurant-menus/releases/download/v2026.12/MenuItem.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("MenuItem.parquet")
```

## Schema Preview (`MenuItem.parquet`)

| Column | Parquet Type |
| --- | --- |
| `id` | `VARCHAR` |
| `menu_page_id` | `VARCHAR` |
| `price` | `VARCHAR` |
| `high_price` | `VARCHAR` |
| `dish_id` | `VARCHAR` |
| `created_at` | `VARCHAR` |
| `updated_at` | `VARCHAR` |
| `xpos` | `VARCHAR` |
| `ypos` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-nyplmenu-d&utm_source=github&utm_medium=dataset&utm_campaign=nypl-historical-restaurant-menus) for structured `google_maps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset nypl/whats-on-the-menu and original public platform records) and enriched with reproducible refresh tooling._
