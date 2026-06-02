# UPDATE_LOG: Proposal — NWIS IV no-data sentinel (-999999)

**Date**: 2026-06-02
**Author (agent)**: builder-agent
**Slug**: nwis-iv-no-data-sentinel-minus-999999
**Proposed node type**: knowledge
**Target graph**: domain-knowledge

---

## Justification (the "why")

NWIS IV time series declare a no-data sentinel (e.g., -999999) that must be treated as missing so catalogs don’t chart/aggregate it as a real streamflow value.

## Source context

data/snapshots/d3-usgs-nwis-suwannee-24h.json: value.timeSeries[0].variable.noDataValue=-999999.0

## Proposed node

```json
{
  "id": "knowledge:domain:nwis-iv-no-data-sentinel-minus-999999",
  "type": "concept",
  "data": {
    "title": "NWIS IV no-data sentinel (-999999)",
    "description": "NWIS IV time series declare a no-data sentinel (e.g., -999999) that must be treated as missing so catalogs don’t chart/aggregate it as a real streamflow value.",
    "category": "domain-proposed",
    "path": "docs/domain/proposed/nwis-iv-no-data-sentinel-minus-999999.md",
    "tags": [
      "domain",
      "proposed"
    ]
  },
  "relationships": {
    "parent": "knowledge:domain:root",
    "children": []
  }
}
```

## Reviewer notes

_(none)_
