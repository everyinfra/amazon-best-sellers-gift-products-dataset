# Amazon Best Sellers Seasonal Gift Products & Pricing Dataset

> Amazon best-selling gift listings with prices, star ratings, review counts, and titles — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-218-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`218` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/amazon-best-sellers-gift-products-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `amazon_2024_valentines_best_sellers.parquet` | 218 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/amazon-best-sellers-gift-products-dataset |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `amazon_2024_valentines_best_sellers.parquet` | 218 | 0.03 MB | title, brand, description, starsBreakdown/3star, starsBreakdown/4star |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/amazon-best-sellers-gift-products-dataset/releases/download/v2026.12/amazon_2024_valentines_best_sellers.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("amazon_2024_valentines_best_sellers.parquet")
```

## Schema Preview (`amazon_2024_valentines_best_sellers.parquet`)

| Column | Parquet Type |
| --- | --- |
| `title` | `VARCHAR` |
| `brand` | `VARCHAR` |
| `description` | `VARCHAR` |
| `starsBreakdown/3star` | `VARCHAR` |
| `starsBreakdown/4star` | `VARCHAR` |
| `starsBreakdown/5star` | `VARCHAR` |
| `reviewsCount` | `VARCHAR` |
| `price` | `VARCHAR` |
| `price/currency` | `VARCHAR` |
| `price/value` | `VARCHAR` |
| `categoryPageData/productPosition` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Fetch today's live Amazon Best Sellers, product details, and reviews via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-amzbest-a&utm_source=github&utm_medium=dataset&utm_campaign=amazon-best-sellers-gift-products-dataset
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset kanchana1990/2024-amazon-best-sellers-top-valentine-gifts and original public platform records) and enriched with reproducible refresh tooling._
