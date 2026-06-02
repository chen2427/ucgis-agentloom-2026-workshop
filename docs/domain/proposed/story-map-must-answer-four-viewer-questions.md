# Story map narrative: answer four viewer questions at a glance

## Claim

A catalog / story-map style viewer should be able to answer these four plain-language questions **without** reading JSON paths:

1. **Where is the data from?** (source + provenance)
2. **What is it?** (what the dataset represents)
3. **How can I reuse it?** (expected downstream uses / constraints)
4. **What is on screen right now?** (what the current view is showing: counts, time window, filters)

## Why we need this in the domain KG

The builder behavior **“Catalog UI must tell the full story (8 visible sections)”** is structural: it enforces that sections exist, not that they contain quick, human-friendly answers.

This node documents a narrative convention that catalog authors can apply across sources so first-time viewers get an at-a-glance understanding.

## Evidence (workshop context)

- Catalog UIs are required to include the 8 storytelling sections, but those sections can still be too technical.
- In the D3 streamflow catalog, an "At a glance" panel can be populated from loaded data (e.g., site count and time window) to answer “what is on screen now”.
