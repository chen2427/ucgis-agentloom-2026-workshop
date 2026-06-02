# NWIS Instantaneous Values: no-data sentinel -999999

## Claim

USGS NWIS Instantaneous Values (IV) JSON declares a **no-data sentinel** value (commonly **`-999999`**) for a time series, and catalog/ingest code must treat measurements equal to this sentinel as **missing** (not a real observation).

## Evidence (vendored snapshot)

Source: `data/snapshots/d3-usgs-nwis-suwannee-24h.json`

- The time series declares a `noDataValue`:
  - Path: `value.timeSeries[0].variable.noDataValue`
  - Observed value: `-999999.0`

## Where it appears in the schema

- Time series variable metadata:
  - `value.timeSeries[*].variable.noDataValue` (number)
- Individual observations:
  - `value.timeSeries[*].values[*].value[*].value` is a **string** numeric payload.

## Why this matters

- Without this convention, an ingest pipeline may plot/aggregate `-999999` as an extreme discharge value and produce incorrect charts/statistics.

## Notes

- The workshop menu calls this out as a D3 “foot-gun”: `value=-999999 means no data`.
- A safe ingest convention is: parse observation values as numbers, then drop/NULL any values equal to the declared `noDataValue`.
