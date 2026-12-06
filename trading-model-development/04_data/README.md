# Market Data

Keep raw, processed, and metadata separate.

- `raw/`: immutable vendor/source downloads
- `processed/`: reproducible cleaned and transformed data
- `metadata/`: source, symbol mapping, timezone, timeframe, coverage, missing bars, and adjustment notes

For each dataset record:
- Provider and instrument
- Download date and licence/redistribution terms
- Start/end timestamps and timezone
- Timeframe and timestamp convention
- Bid/ask/mid OHLC definition
- Missing bars, duplicates, and quality checks
- Spread, commission, swap, and slippage assumptions

Do not commit large market-data files to Git by default.
