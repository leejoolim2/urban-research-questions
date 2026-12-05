# Example 4 · Data Environment Assessment (Chapter 7)

> **Illustrative example.** Written to show what a completed sheet looks like, using the Boeung Tamok case from Chapters 6 and 11. Entries marked *to be confirmed* describe checks a student would still have to make. Nothing on this page is a verified finding, and it cites no studies: find and read your own.

| Variable (exact) | Dataset | Spatial unit / interval | Obtainable? | Time and cost | Type | Status |
|---|---|---|---|---|---|---|
| Water or land, per 10 m cell, dry season, each year 2015–2025 | Sentinel-2 optical imagery | 10 m; images every 5–10 days, usable mainly in dry months | Public, free | ~2 weeks to learn and process; no cost | C | Confirmed available (downloaded test scenes) |
| Water extent in the wet season, for the seasonal check | Sentinel-1 radar | ~10 m; regular | Public, free | Harder to process; ~2 extra weeks | C | Confirmed available; optional |
| Baseline before 2015 | Landsat | 30 m | Public, free | ~1 week | C | Confirmed available |
| Distance to nearest road at each date | OpenStreetMap (current network) + roads digitised from imagery for past dates | Road segment | Public, free | ~2 weeks of digitising | C | Confirmed available; historical roads are my own work |
| Date of allocation instrument covering each area | Published sub-decrees and similar instruments; civil-society compilations | Named area; date of instrument | Public, but scattered | ~4–6 weeks to find, date and match to areas | C | **Unknown** (matching to areas not yet tested) |
| Land price near each section | Online real-estate listings (asking prices) | Listing point; current only | Public | ~1 week | C | Confirmed available; indicative only |

- **Binding constraint:** date of allocation instrument per area. It is the only variable still *unknown*, and the L3 design depends on it.
- **Plan to convert the unknown:** in the first two weeks, check which instruments for this lake are already compiled by civil-society organisations; take three instruments and try to match each to an area on the imagery. If all three match, the variable is *confirmed available*.
- **The dataset that forces a redesign if unobtainable:** the allocation instruments. **Plan if that happens:** keep L3 with road access as the only explanatory variable, state that allocation timing could not be measured, and strengthen L1 and L2.
- **Seasonal caution:** compare dry season with dry season only. A wet/dry mismatch would show a loss of water that is partly just the calendar (Chapter 11 §4.2).


---
*From Urban Problems to Research Questions* · companion repository · free to copy and adapt for teaching (see LICENSE).
