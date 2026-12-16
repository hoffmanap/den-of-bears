# Data files

- **parcels_master.json** — the live map dataset. One record per parcel with exactly the fields the map's tooltips use (owner, address, mailing address, assessed value, cluster/color, lat/lon, polygon). This is what `build_map.py` renders.

- **regrid_raw_archive.json** — the full Regrid record archive, keyed by APN. Reconstructed from the original bulk Regrid CSV exports (`ca-project*.csv`, 17 files covering most of the county) plus the individually-pasted Regrid detail-page dumps for parcels pulled one at a time. Each record carries everything Regrid returns for that parcel — structure details (year built, sq ft, beds/baths), sales history, zoning, FEMA flood/risk data, demographics, legal description, etc. — not just the subset used in the map today.

  Coverage: 2,588 of the map's 2,975 parcels (87%) have a full raw record here. The remaining ~13% were merged into the map from manually-typed batches early in the project, before this archive existed, and their original Regrid pulls were not retained.

  Use this file if you ever want to add a new field to the map's tooltips (e.g. year built, FEMA flood zone) without re-pulling Regrid — look the APN up here first.
