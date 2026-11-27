---
name: structure
description: Validate catastrophe models for reinsurers, brokers and Lloyd's syndicates using Structure's physically solved alternative histories of real floods, wildfires and earthquakes, AAL/OEP return-period metrics, parameter loss matrices, assumption sensitivity tables, custom GPU scenario runs and Sentinel-1/Capella SAR evaluations.
---

# Structure Catastrophe Simulation & Model Validation

Structure (`https://app.structure.ml/mcp`) simulates real floods, wildfires and earthquakes thousands of times, building by building, so catastrophe modelling, pricing and exposure teams can validate models on alternative histories ("digital sisters"), cascading effects and standardized international exposure data.

## Key Procedures

1. **Catalog inspection and pricing fitness**
   - Call `list_catalogs` first to see available flood, wildfire and earthquake catalogs, sister counts, AAL and whether each catalog is marked `fit_for_pricing` (always state when a catalog is not fit for pricing and why).
   - Call `catalog_metrics` for tabulated AAL (ground-up, gross, ceded, net) and OEP/AEP return-period curves. Never invent or interpolate untabulated numbers.

2. **Alternative histories, matrices and model validation**
   - Call `find_sisters` (`worst`, `mildest`, `band`, `index`, `random`) or `get_sister` to inspect individual alternative histories and their 3D viewer links.
   - Call `list_parameters` and `sister_matrix` to cross two hazard parameters (for example wind speed × wind direction or rainfall rarity × storm track shift) into a binned damage and AAL-share table.
   - Call `catalog_models` for solver physics, 3D terrain, exposure and vulnerability provenance, and `catalog_sensitivity` for paired AAL/OEP shifts under changed assumptions.
   - For wildfire validation, call `get_sar_observations` and `evaluate_run_sar` to score runs against Sentinel-1A, Capella X-band SAR and CAL FIRE DINS inspections.

3. **Quote before starting GPU runs**
   - Always call `quote_runs` or `quote_scenario` (spends zero tokens), present the token estimate and `max_tokens` ceiling to the user, and call `start_runs` or `start_scenario` only after explicit user confirmation.
