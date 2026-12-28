# Binance USDS-M perpetual futures historical data

This three-year panel contains five-minute observations for 50 Binance USDS-M perpetual futures.
The UTC date range is 2024-01-01 through 2026-12-26, inclusive.
The panel was rebuilt using public Binance Vision archives.
The data are stored as quarterly Zstandard-compressed Parquet files under `data/`.
The column schema, shard row counts, byte sizes, and SHA-256 digests are listed in `manifest.json`.
Verify each downloaded file against its listed SHA-256 digest.
