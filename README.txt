Smart Route & Toll Optimizer PWA — v10

GitHub Pages repository folder: smart-route-optimizer/
Upload all files in this package to the repository root, replacing the existing files.

Package files: index.html, sw.js, manifest.json, icon-192.png, icon-512.png, icon-maskable-512.png, README.txt.

New in v10:
- Auto-Estimate Route Tolls resets all plazas and pass counts before applying one matching delivery-zone profile.
- Zone profiles use delivery-stop postcodes and address keywords. Specific Bangi/Kajang/Balakong and Puchong zones take precedence over the broader central postcode band.
- Updated Class 1 SILK rates to RM1.80; LDP remains RM2.10; BESRAYA remains RM1.85.
- Optional Pre-Hub Feeder Stop and full Google Maps loop in the requested stop sequence.
- Service-worker cache version bumped to v10.

Important: Toll profiles are estimates based on the requested postcode/area rules, not live route detection. Confirm actual toll plazas in Waze or Google Maps before driving. The Google Maps link includes all active stops; Google Maps may impose waypoint limits or reorder stops depending on device/app support.


New in v10:
- Auto-Estimate scans postcodes and area names from Pre-Hub Feeder Stop, Main Collection Hub and Delivery Stops only. Home Base and Helper Location are excluded.
- Deep South, South-West, East, North, Far North and West corridor profiles added.
- North + South/East routes receive an additional LDP Penchala ×2 cross-town allowance.
- Far North selects GCE Lagong ×2 at RM1.75/pass plus RM2.30 manual LATAR allowance (RM5.80 before contingency).
- Every auto-estimate resets all plaza checkboxes, pass counts and manual allowance first.
- 10% toll contingency retained; service-worker cache bumped to v10.

Profile totals are planning estimates, not live toll quotes. Confirm the actual route and toll plazas in Waze/Google Maps before driving.


Version 11 updates:
- Delivery stops now have separate Company / Address and 5-digit Postcode fields.
- Maps and Waze navigation use Company / Address, appending postcode only when needed.
- Toll corridor estimation reads delivery postcode fields plus Pre-Hub Feeder and Main Collection Hub; Home Base and Helper are excluded.
- Per-stop 2-way return checkbox optionally adds Konica Minolta after the delivery stops.
- Service worker cache version bumped to v11.
