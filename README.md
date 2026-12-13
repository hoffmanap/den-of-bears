# Den of Bears

Parcel-level ownership-network map for a cluster of Alameda County, CA properties (Dublin, Livermore, Pleasanton) — part of the Knokol Maps series.

Clusters parcels by shared mailing address to surface common beneficial ownership behind a set of distinct entity names. Built from:

- **Regrid parcel extracts** (live data) — 1,732 parcels across Dublin/Livermore/Pleasanton
- **Alameda County's public 2018 parcel-boundary layer** — used to resolve addresses that didn't land cleanly in a Regrid pull, and to draw real parcel boundaries under every point

## Viewing

Open `index.html` directly, or via GitHub Pages once enabled for this repo (Settings → Pages → Deploy from branch → `main` / root).

## Legend

- **Gold ring** — confirmed portfolio target address (from the original asset list)
- **Orange** — confirmed network member (shares a mailing address with a known entity)
- **Amber** — probable network member: mails to, or sits immediately beside, a confirmed network address, but no owner name on file to confirm
- **Navy** — government-owned parcel
- **Light gray** — individually owned, no shared-address link found
- **Dashed square marker** — sourced from the 2018 county layer rather than a live Regrid pull (no owner name available)

## Data notes

- Regrid data is live/current; the county layer is a static 2018 snapshot and does not include owner names, only mailing addresses.
- "Probable network" parcels are a strong circumstantial signal, not a confirmed match — verify with a Regrid or Assessor owner-name lookup before treating them as confirmed.
