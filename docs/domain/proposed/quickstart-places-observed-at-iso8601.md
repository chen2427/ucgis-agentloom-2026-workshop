# Quickstart places use ISO 8601 `observed_at`

## Source

- File: `data/workshop/quickstart-places.geojson`
- Object path: `features[*].properties.observed_at`

## Convention

`properties.observed_at` is an **ISO 8601 / RFC 3339** date-time string that includes a
timezone offset.

Example value (from the sample):

- `2026-05-15T12:00:00+00:00`

## Contrast note

This quickstart sample intentionally uses **string timestamps with an offset**, in
contrast to the D1 USGS earthquake snapshot which uses **epoch milliseconds**.