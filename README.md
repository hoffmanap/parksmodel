# El Paso Parks — Huff Visitation Model

An interactive Huff/gravity spatial-interaction model of park visitation in El Paso, TX, built from cell-device home-location data, City of El Paso PARD amenity/facility data, ACS block-group demographics, and a k-means behavioral reclassification of park types.

Open `index.html` directly, or serve the repo with GitHub Pages, to explore:

- **Park explorer** — per-park modeled Huff catchment, demographic profile, and an aerial (satellite) map of the park and its 14 nearest neighbors, with clickable labels to jump between parks.
- **Service areas** — modeled service-area tessellation by behavioral park cluster.
- **Demographic drivers** — which home-neighborhood demographics predict visitation share by behavioral park cluster, citywide.
- **Model validity** — held-out validation of the Huff fit by cluster.
- **Old vs. new typology** — how the behavioral classification reshuffles the city's administrative (acreage-based) park types.
- **Park type: draw distance** — a focused, apples-to-apples comparison of Community Parks vs. the newly added Pocket Parks batch, built from raw device-location re-derivations for both park types.

Data sources: UberMedia/Near-type device-location extracts (visitor home report), City of El Paso PARD facility & amenity inventory, City of El Paso GIS park points, 2022/2024 ACS 5-year block-group estimates. Modeled Huff shares are estimates, not observed counts outside the raw sample.
