Smart Route & Toll Optimizer PWA — v9

GitHub Pages repository folder: smart-route-optimizer/
Upload all files in this package to the repository root, replacing the existing files.

Package files: index.html, sw.js, manifest.json, icon-192.png, icon-512.png, icon-maskable-512.png, README.txt.

New in v9:
- Auto-Estimate Route Tolls resets all plazas and pass counts before applying one matching delivery-zone profile.
- Zone profiles use delivery-stop postcodes and address keywords. Specific Bangi/Kajang/Balakong and Puchong zones take precedence over the broader central postcode band.
- Updated Class 1 SILK rates to RM1.80; LDP remains RM2.10; BESRAYA remains RM1.85.
- Optional Pre-Hub Feeder Stop and full Google Maps loop in the requested stop sequence.
- Service-worker cache version bumped to v9.

Important: Toll profiles are estimates based on the requested postcode/area rules, not live route detection. Confirm actual toll plazas in Waze or Google Maps before driving. The Google Maps link includes all active stops; Google Maps may impose waypoint limits or reorder stops depending on device/app support.
