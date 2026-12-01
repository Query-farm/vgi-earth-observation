<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Optical and radar region histories</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-earth-observation/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-earth-observation/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-earth-observation/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-earth-observation?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/earth-observation/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-earth-observation</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Parcel-level vegetation and water histories from public satellite imagery, in SQL.
`parcel_series` takes your parcel polygons and returns one row per parcel and observation or
month: it searches public STAC APIs or static STAC ItemCollections, aligns bands to a common grid,
masks Sentinel-2 cloud classes, computes NDVI/NDWI/NBR, forms monthly median composites and flags
declines, so the results join directly to your existing tables.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/earth-observation/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'earth_observation' AS earth_observation (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-earth-observation@v0.3.0 vgi-earth-observation-worker'
);

-- List the bundled parcel IDs
SELECT parcel_id
FROM earth_observation.main.sample_parcels
ORDER BY parcel_id;

-- Find vegetation declines in two synthetic parcels
SELECT parcel_id, round(mean_index, 2), decline
FROM earth_observation.main.parcel_series(
  (SELECT * FROM earth_observation.main.sample_parcels)
)
ORDER BY parcel_id, observed_at;

-- Inspect a synthetic radar-return decrease and an explicit missing
-- observation
SELECT observed_at::DATE AS observed_date, round(mean_db, 1), status
FROM earth_observation.main.radar_series(
  (
    SELECT parcel_id AS region_id,
    geometry_wkb FROM earth_observation.main.sample_parcels WHERE parcel_id='field-a'
  ),
  polarizations := 'vv'
)
ORDER BY observed_at;
```

## Documentation

- **[Orchard: Optical and radar region histories](https://query.farm/products/orchard/connectors/earth-observation/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/earth-observation/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
