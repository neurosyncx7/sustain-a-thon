# PS-13-S3 research status (source of truth for /web copy)

Last updated: 2026-09-26. This file is the only place the web app's content layer should pull
numbers/claims from — never hardcode a figure in a component that isn't traceable to here.

## What's real and verified (R1, R2 — done)
- **Ingestion** (`research/ingestion/fetch_tropomi.py`, `fetch_era5.py`): pulls real Sentinel-5P
  L2 CH4 granules from the public anonymous MEEO AWS mirror and real ERA5 (boundary_layer_height,
  surface pressure, 10m/100m wind) from Open-Meteo's keyless archive API. **Run end-to-end
  against live data on 2026-09-26**, not mocked:
  - 2024-01-15, India: 3 real TROPOMI orbits (32416-32418) intersect the bbox; 19,619 pixels
    survive the qa_value≥0.5 filter. Mean XCH4 = 1931.8 ppb (matches real global background for
    Jan 2024), dry-air column ≈ 344.6k mol/m² (consistent with the p_s/(g·M_air) sanity check
    in the derivation doc). Data committed at `data-pipeline/tropomi/CH4/2024-01-15/`.
  - Real ERA5 pulled for all 6 known candidate sites, 2024-01-10..20, at
    `data-pipeline/era5/<site>.parquet`.
- **Continuity-equation derivation** (`research/derivations/continuity_equation.md`): full
  chain from 3D mass conservation to the operational column-divergence formula, including the
  ppb→mol/m² conversion using the product's own `dry_air_subcolumns`, the averaging-kernel
  attenuation mechanism (using real `column_averaging_kernel`/`degrees_of_freedom_methane`),
  and why the background-subtraction step belongs *after* the divergence (in flux space), not
  before it (in concentration space) — the key correction to the original proposal.

## R1 at scale (2026-09-26): two years of real TROPOMI over India
GitHub Actions extraction (`.github/workflows/extract-tropomi.yml`, data on the `data` branch):
2023-01..2024-12, **1,365 OFFL L2 CH4 granules, 9,600,099 pixels with qa>=0.5** inside the India box.
10 granules failed to open (HDF errors) and are logged in `tropomi/logs/*.json`, not silently dropped.
Monsoon coverage collapse, measured: July 2023 = 11,966 usable pixels vs December 2024 = 859,115. Per-day average over 2023-2026: July 600 vs December 26,554 (~44x).

## R3: quantifier comparison on real stacks (done; final method)
Wind-rotated, footprint-drizzled stacks with monsoon months excluded, overpasses weighted by their
background noise and the albedo/aerosol bias removed (ABD) - the configuration R4 + R5 selected - three quantifiers on the same stack,
bootstrap 68% intervals, and an empirical null from **24 pseudo-sites** 60-90 km away using the same
overpasses (`research/validation/r3_known_sites.py` -> `data-pipeline/r3/known_sites.json`).
Rates in t/h at gamma=1 (TROPOMI's ECMWF 10 m wind; ERA5 suggests gamma ~1.2-1.3, applied in R6).

| Site (20 km radius) | overpasses | IME t/h [68%] | CSF t/h [68%] | Divergence t/h [68%] | floor 1 sigma |
|---|---|---|---|---|---|
| Jawaharnagar landfill, Hyderabad | 80 | 8.6 [7.3, 10.3] (z 2.0) | 9.6 [6.7, 12.1] (z 1.9) | 12.2 [9.9, 14.4] (z 3.6) | 3.7 |
| Pirana landfill, Ahmedabad | 206 | 7.6 [6.6, 8.4] (z 1.3) | 13.9 [11.9, 15.6] (z 4.3) | 9.6 [8.4, 11.1] (z 4.1) | 2.7 |
| Khajod landfill, Surat | 193 | 11.6 [10.3, 12.9] (z 1.6) | 18.2 [15.6, 20.5] (z 3.0) | 14.4 [12.0, 16.7] (z 3.9) | 4.6 |
| Deonar/Mumbai landfill | 164 | 43.3 [39.8, 46.5] (z 5.3) | 60.1 [52.9, 67.8] (z 3.7) | 53.2 [47.9, 60.7] (z 5.2) | 11.0 |
| Jharia coal field, Jharkhand | 101 | 4.2 [2.9, 5.6] (z 1.2) | 20.4 [18.4, 22.5] (z 3.5) | 17.1 [15.5, 19.1] (z 5.2) | 3.5 |
| Korba coalfield, Chhattisgarh | 84 | 2.0 [1.2, 2.9] (z 0.6) | -1.8 [-3.9, -0.3] (z -0.4) | -2.8 [-4.7, -1.1] (z -0.8) | 3.0 |

Findings:
- **Divergence detects all five known landfill/coal emitters above 3 sigma** (Jawaharnagar 3.2,
  Pirana 3.6, Khajod 3.3, Mumbai/Deonar 5.0, Jharia 5.3); cross-sectional flux 4 of 5, IME 1 of 5.
- Korba coalfield: null (z -0.8), consistent with the published EGU 2025 finding that TROPOMI sees
  lower Indian coal emissions than bottom-up inventories.
- Pseudo-site null means are ~0: the local-plane background + stacking is unbiased. The null spread
  is the honest floor: ~3-5 t/h (1 sigma) inland, 11 t/h at the coastal Mumbai site. This
  **corrects** the earlier analytic ~2 t/h estimate, which ignored real background variability.
- Methodological lesson recorded on purpose: with 8-12 pseudo-sites the z-scores moved by up to ~1
  between runs; 24 shared pseudo-sites make R3 and R4 agree exactly. z is itself an estimate.
- At 5.5 km pixels a 20 km radius captures a *cluster* (e.g. greater Hyderabad), not one facility;
  rates exceed single-facility snapshots such as Carbon Mapper's ~5.9 t/h at Jawaharnagar.

## R4: controlled ablation (done)
`research/validation/r4_ablation.py` -> `data-pipeline/r3/ablation.json`. Each row adds one component;
divergence z vs the same 24-pseudo-site null; last column = mean 1-sigma floor over 6 sites.
**Correction (2026-09-26):** the first R4 run built its "raw" baseline from `StackConfig()` defaults that
had already become the final method, so rows 1-2 silently included monsoon exclusion and noise
weighting. The baseline now switches every component off explicitly; the table below is the rerun.

| Variant | Jawaharnagar | Mumbai/Deonar | Jharia | Pirana | Khajod | floor t/h |
|---|---|---|---|---|---|---|
| raw | -0.5 | 6.1 | 2.2 | 0.2 | 0.2 | 7.3 |
| +detrend | -0.7 | 6.2 | 2.1 | 0.2 | 0.0 | 7.1 |
| +monsoon_aware | -1.1 | 6.3 | 2.2 | -0.0 | -0.2 | 6.9 |
| +wind | 1.7 | 5.8 | 3.0 | 1.8 | 2.8 | 5.9 |
| combined | 3.3 | 4.6 | 4.4 | 3.2 | 3.1 | 5.4 |
| +ABD | 3.2 | 5.0 | 5.3 | 3.6 | 3.3 | 5.0 |
| +KPW | 3.6 | 5.2 | 5.2 | 4.1 | 3.9 | 4.8 |

Conclusions (what earns its keep):
- The floor falls at every step: 7.3 (raw) -> 7.1 (plane background) -> 6.9 (monsoon exclusion +
  noise weighting) -> 5.9 (wind rotation) -> 5.4 (footprint drizzle) -> 5.0 t/h (ABD, from R5).
- **Wind rotation is the dominant single component** (Jawaharnagar -1.1 -> 1.7, Pirana 0.0 -> 1.8).
- **Only the combined method lifts every known emitter above 3 sigma**; drizzle adds +1.6
  (Jawaharnagar) and +1.4 (Jharia); ABD adds a further +0.9 at Jharia and +0.4 at Pirana.
- Detrending and monsoon exclusion alone barely move site z-scores; their value is unbiased
  backgrounds and honest coverage (unobserved months are reported as unobserved, never as zero).
- Limitation: Mumbai is an extended coastal cluster; its raw z (6.1) is partly land/sea contrast
  and falls to 4.6-5.0 once the method models a wind-aligned point source. Flagged, not hidden.

## National blind screen (done, 2026-09-26)
`research/screening/national_screen.py`: per-day flux divergence on the real 0.1 deg grids
(daily 160 km Gaussian background removed, product ECMWF winds), averaged over 2023-2024; candidates
= local maxima above 3 robust sigma with >= 40 valid days (`data-pipeline/web/candidates.json`,
labelled by country and nearest place from Natural Earth; no facility attribution yet).
**Blind recovery with no site list given** (`data-pipeline/web/blind_recovery.json`):
Ghazipur landfill, Delhi 3.8 km (rank 4); Jawaharnagar 5.8 km (rank 28); Jharia/Dhanbad 6.6 km
(rank 9); Pirana/Ahmedabad 15.3 km (rank 19). Not recovered: Khajod (also insignificant in R3),
Korba (null in R3), Mumbai/Deonar (coastal: divergence needs observed neighbours, lost over sea).
Top candidates also include documented hotspots outside India (Dhaka, Lahore), and in India the
Upper Assam oil fields near Dibrugarh (z 6.6), Lucknow, Ranchi, Guwahati, Aligarh, Shivamogga.
Candidates in paddy regions (e.g. Bahraich) and coastal Kutch need attribution/artifact checks (R5).

## R5: the invented algorithms, tested one by one on real data (updated 2026-09-27)
`research/validation/r5_algorithms.py` -> `data-pipeline/r5/*.json`. Each test's pass mark is in the code
before the run; status of every design is generated into `data-pipeline/inventory/algorithms.json`
(10 validated and running, 1 partial, 4 failed, 4 not built).

| Algorithm | Test on real TROPOMI | Result | Status |
|---|---|---|---|
| ABD albedo/aerosol bias decorrelation | final vs final+ABD, 6 sites, 24-site null | mean z 3.74 -> 4.06; floor 5.4 -> 5.0 t/h | **validated, running** |
| KPW phase-weighted stacking | final vs final+KPW | mean z 4.06 -> 4.37; floor 4.96 -> 4.76 t/h | **validated, running** |
| OBC injection-recovery | 5-40 t/h plumes added to real pixels of 24 pseudo-sites | slope 0.992 (R^2 0.9999); P(z>3) 5 t/h 8%, 10 t/h 46%, 20 t/h 100%, 40 t/h 100% | **validated, running** |
| Confirmed-tier gate (BY-FDR + corroboration) | 6 references + 36 fake candidates | BY alone admits 2/36 fakes; with the second-estimator check 1/36; 4/5 emitters confirmed | **validated, running** |
| EIV-CRF CO/CH4 ratio | CO stacked like CH4, same overpasses | ratio clears the combustion boundary at 3/5 (khajod, deonar, jharia); passed narrowly with the KPW method (2/5 before) | **validated, running** (process evidence only) |
| VOIT tasking | backtest: 2023-24 VOI vs re-detection in 2025-26 | top third 54% vs rest 18% (Fisher p 0.025, n 41) | **validated, running** |
| WIT wind-invariance | centred vs edge-offset injected sources | false-reject 25%, power 4% | failed |
| PSSI-lite sparse + smooth | 3.4-year divergence field | recovery 0 vs screen 3; sign-flipped detections 40 vs 35 | failed |
| DiverSR off-grid refinement | sub-cell peak fit | blind distance 7.9 -> 8.7 km | failed |
| PW-HHP wind projection | national screen | noise down, recovery 4 -> 3 | failed |
| EFA land-use attribution | OSM facilities vs cited sectors of 7 references | runs on GitHub Actions (Overpass API) | pending first run |

Lessons kept on purpose:
- The national 3-sigma screen is a lead list, not evidence: on the 3.4-year field the sign-flipped map gives
  35 "detections" against 37 real ones. Significance comes only from each site's own stack and null.
- Single-site z >= 3 is not a 0.13% test (coastal pseudo-sites near Surat reach z ~4). Hence "confirmed"
  needs BY-FDR plus an independent check.
- Detection limit (OBC): ~10 t/h for 50% detection over the stacked record.

## R6: the integrated inventory (done; refreshed by `.github/workflows/inventory.yml`)
`research/pipeline/run_inventory.py` chains only validated components: final stack -> divergence ->
24-site null (z, Student-t p) -> BY-FDR q over the whole tested family (7 reference sites + every national
candidate that is not one of them) -> Monte Carlo rate (4000 draws: overpass bootstrap + null-structure noise,
x per-site ERA5 gamma, / OBC slope) -> WRPI priority (sector cost, abatable share, AR6 GWP20, x (1 - q)).
Output: `data-pipeline/inventory/inventory.json` with, for every site, the orbits used, overpasses per month,
first/last overpass, wind, the stack image, z/p/q, calibrated t/h (16/50/84%), and the priority numbers.
Tiers: confirmed (q <= 0.05), detected (z >= 3), tentative (2 <= z < 3), not detected (upper limit).

<!-- R6-TABLE -->
Generated 2026-12-25T12:51 UTC from TROPOMI 2023-01-01..2026-12-22, 21,960,782 pixels, 64 sites tested: 11 confirmed, 14 at z >= 3.

| # | Site | Tier | t CH4/h [68%] | z | q (BY) | Sector | t CO2e20 per INR lakh |
|---|---|---|---|---|---|---|---|
| 1 | Ghazipur landfill, Delhi | confirmed | 30.5 [26.0, 35.3] | 8.8 | 0.000 | landfill | 653 |
| 2 | near Lahore | confirmed | 37.1 [31.1, 43.5] | 7.8 | 0.000 | landfill | 651 |
| 3 | near Dhaka | confirmed | 77.5 [68.5, 87.6] | 12.6 | 0.000 | landfill | 650 |
| 4 | Deonar/Mumbai landfill | confirmed | 63.6 [50.2, 77.9] | 5.4 | 0.001 | landfill | 645 |
| 5 | Pirana landfill, Ahmedabad | confirmed | 14.2 [10.8, 17.8] | 4.7 | 0.003 | landfill | 642 |
| 6 | near Dhaka | confirmed | 82.5 [71.5, 94.3] | 10.4 | 0.000 | landfill | 642 |
| 7 | Khajod landfill, Surat | confirmed | 20.7 [14.8, 26.7] | 3.8 | 0.015 | landfill | 639 |
| 8 | Jawaharnagar landfill, Hyderabad | confirmed | 16.7 [11.9, 21.6] | 3.9 | 0.014 | landfill | 639 |
| 9 | 48 km from Sadiqabad | confirmed | 19.4 [16.2, 23.0] | 9.0 | 0.000 | unattributed | 620 |
| 10 | near Chattogram | confirmed | 52.8 [36.9, 69.7] | 3.4 | 0.043 | unattributed | 614 |
| 11 | Jharia coal field, Jharkhand | confirmed | 21.6 [16.3, 26.9] | 4.4 | 0.005 | coal | 344 |
| 12 | near Nawabganj | detected | 11.0 [7.2, 15.1] | 3.1 | 0.070 | unattributed | 591 |
| 13 | 129 km from Rajkot | detected | 12.8 [8.3, 17.5] | 3.1 | 0.070 | unattributed | 584 |
| 14 | 80 km from Panaji | detected | 25.0 [13.0, 38.0] | 3.1 | 0.070 | unattributed | 576 |
| 15 | 38 km from Dibrugarh | tentative | 26.7 [16.1, 37.7] | 2.7 | 0.215 | oil_gas | 29166 |
| 16 | near Nawabganj | tentative | 13.8 [9.0, 18.8] | 3.0 | 0.077 | unattributed | 574 |
| 17 | near Lucknow | tentative | 13.7 [7.9, 19.8] | 2.6 | 0.176 | landfill | 533 |
| 18 | 98 km from Burhanpur | tentative | 7.3 [3.6, 10.9] | 2.4 | 0.217 | landfill | 501 |
| 19 | 58 km from Panaji | tentative | 21.7 [11.2, 31.9] | 2.4 | 0.218 | unattributed | 492 |
| 20 | 60 km from Bhuj | tentative | 13.4 [4.6, 22.0] | 2.4 | 0.221 | unattributed | 474 |
| 21 | 133 km from Bhuj | tentative | 27.5 [14.5, 41.4] | 2.3 | 0.247 | unattributed | 474 |
| 22 | 26 km from Shwebo | tentative | 9.3 [4.7, 14.1] | 2.3 | 0.266 | unattributed | 450 |
| 23 | 64 km from Bhagalpur | tentative | 11.6 [5.5, 17.6] | 2.1 | 0.325 | unattributed | 431 |
| 24 | near Shivamogga | tentative | 21.8 [11.5, 32.5] | 2.2 | 0.300 | unattributed | 429 |
| 25 | 81 km from Nawabganj | tentative | 12.9 [6.0, 20.2] | 2.0 | 0.352 | unattributed | 399 |
| 26 | 64 km from Hoshiarpur | tentative | 6.2 [1.9, 10.6] | 2.0 | 0.400 | unattributed | 376 |
| 27 | near Hosapete | tentative | 12.3 [5.9, 19.1] | 2.0 | 0.352 | coal | 232 |
| 28 | 65 km from Ranchi | not detected | < 27.9 | 2.0 | 0.352 | coal | - |
| 29 | 105 km from Pune | not detected | < 29.3 | 1.4 | 0.657 | unattributed | - |
| 30 | 30 km from Davangere | not detected | < 26.0 | 1.6 | 0.531 | unattributed | - |
| 31 | 49 km from Tumakuru | not detected | < 23.7 | 1.9 | 0.384 | unattributed | - |
| 32 | 43 km from Guwahati | not detected | < 24.6 | 1.5 | 0.625 | unattributed | - |
| 33 | 49 km from Bahraich | not detected | < 24.5 | 1.4 | 0.657 | unattributed | - |
| 34 | 127 km from Dera Ghazi Khan | not detected | < 26.3 | 1.1 | 0.956 | unattributed | - |
| 35 | 100 km from Bhuj | not detected | < 28.2 | 0.9 | 1.000 | unattributed | - |
| 36 | 40 km from Phyarpon | not detected | < 20.5 | 1.7 | 0.453 | unattributed | - |
| 37 | 59 km from Proddatur | not detected | < 22.0 | 1.6 | 0.562 | unattributed | - |
| 38 | 37 km from Dhangarhi | not detected | < 21.6 | 1.4 | 0.670 | unattributed | - |
| 39 | 90 km from Bhuj | not detected | < 25.3 | 1.0 | 1.000 | unattributed | - |
| 40 | 133 km from Dera Ghazi Khan | not detected | < 20.3 | 1.4 | 0.657 | unattributed | - |
| 41 | 120 km from Raurkela | not detected | < 18.7 | 1.4 | 0.662 | unattributed | - |
| 42 | 187 km from Bhuj | not detected | < 18.1 | 1.8 | 0.407 | unattributed | - |
| 43 | 26 km from Ranchi | not detected | < 15.2 | 1.9 | 0.384 | unattributed | - |
| 44 | 152 km from Bilaspur | not detected | < 16.0 | 1.5 | 0.582 | unattributed | - |
| 45 | 49 km from Taungoo | not detected | < 15.2 | 1.8 | 0.407 | unattributed | - |
| 46 | near Hosapete | not detected | < 16.9 | 1.4 | 0.657 | coal | - |
| 47 | 187 km from Bhuj | not detected | < 19.8 | 1.6 | 0.574 | unattributed | - |
| 48 | near Dera Ghazi Khan | not detected | < 13.9 | 1.5 | 0.595 | unattributed | - |
| 49 | 68 km from Dhanbad | not detected | < 17.9 | 0.9 | 1.000 | coal | - |
| 50 | 73 km from Bilaspur | not detected | < 13.6 | 1.9 | 0.384 | unattributed | - |
| 51 | 82 km from Shwebo | not detected | < 16.8 | 0.8 | 1.000 | unattributed | - |
| 52 | 93 km from Kolhapur | not detected | < 17.8 | 0.6 | 1.000 | unattributed | - |
| 53 | near Ranchi | not detected | < 14.0 | 0.9 | 1.000 | unattributed | - |
| 54 | 31 km from Hyderabad | not detected | < 18.3 | 0.5 | 1.000 | unattributed | - |
| 55 | 38 km from Hyderabad | not detected | < 15.5 | 0.7 | 1.000 | unattributed | - |
| 56 | 55 km from Hosapete | not detected | < 11.3 | 1.0 | 1.000 | unattributed | - |
| 57 | 59 km from Mandya | not detected | < 12.1 | 0.2 | 1.000 | unattributed | - |
| 58 | near Aligarh | not detected | < 8.1 | 0.2 | 1.000 | unattributed | - |
| 59 | near Myingyan | not detected | < 4.0 | 0.3 | 1.000 | oil_gas | - |
| 60 | Korba coalfield, Chhattisgarh | not detected | < -3.4 | -1.7 | 1.000 | coal | - |
| 61 | near Pyay | not detected | < 3.7 | -0.4 | 1.000 | unattributed | - |
| 62 | 59 km from Zhob | not detected | < 1.1 | -0.8 | 1.000 | unattributed | - |
| 63 | 97 km from Dera Ghazi Khan | not detected | < 0.7 | -0.9 | 1.000 | unattributed | - |
| 64 | 50 km from Hetauda | not detected | < 5.3 | -0.5 | 1.000 | unattributed | - |
<!-- /R6-TABLE -->

## Live operation
- Every 3 h (`live.yml`): newest real TROPOMI pass over India (NRTI stream, ~3 h latency; OFFL fallback) ->
  `data` branch `live/latest.json` + texture, read at request time by `/api/live`.
- Daily: newly published OFFL days are appended to the archive; the inventory then re-runs on everything.

## Explicitly not done
- R5 external validation against Carbon Mapper / UNEP-IMEO MARS plume catalogues (needs their API access).
- PSSI, NDC, KPW, MRI, MC-FOD, PKTD, EFA, VOIT: designed, not implemented (reasons in algorithms.json).
- Facility-level attribution for the national candidates: needs a facility registry (OSM/state PCB lists).
- The rates are cluster rates within 20 km at 5.5 km pixels, not single facilities.
