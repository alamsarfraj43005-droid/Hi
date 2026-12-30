# मेघधार घाटी — Prototype v2 (Critical Fixes + Visual Upgrade)

Branch: feature/meghdhar-valley-prototype · File: meghdhar-valley/index.html · Three.js r128 · 1 unit = 1 m

## v2 में क्या बदला
### Critical fix 1 — River
- River channel अब terrainH() के अंदर ही carve होता है: bed केंद्र पर WATER_Y-1.7 (2.3 m) तक खिंचता है, दोनों ओर RIVER_W+7 तक blend।
- Lake (y=10.5) → waterfall lip (terrain notch, 2-layer falling planes) → river (y=4.0, meander ±2 m channel के भीतर) — पूरा path terrain से ऊपर दिखाई देता है।
- River texture अब scroll होती है (flow +X), ripple canvas texture।
### Critical fix 2 — Railway bridge
- Deck height = crossing के नीचे की max terrain + 5.5 m clearance (min 14 m) — terrain के अंदर जाना संभव नहीं।
- Piers और end abutments terrain पर anchored, height clamp >= 1.5 m, हर pier के नीचे foundation block। Span 92 m (दोनों banks)।
### Visual upgrades
- 4 peak clusters, दो ridged octaves + fbm mask — अलग-अलग silhouettes वाली विशाल पहाड़ें।
- 4 पेड़ species (spire pine / broad cedar / tall deodar / leaning chir), per-cone non-uniform jitter — कोई दो silhouettes एक जैसे नहीं।
- Terraced village अब slope पर ऊँचाई क्रम में, terraces के बीच stone stairs, मंदिर।
- Road पर instanced guardrail posts; viewpoints में हिंदी boards।
- Waterfall 2 layers + pulsing mist; lake waves।

## Asset source / license
- 100% procedural (canvas textures, parametric geometry) — original, CC0, कोई third-party asset नहीं, कोई paid service/credit नहीं।

## Budget (design-time)
| Item | Value |
|---|---|
| File size | ~28 KB single HTML |
| Textures | procedural canvas, 32–128 px |
| Triangles | terrain ~51k + trees (5 cone layers) ~45k + rest; HUD live सत्यापन |
| Draw calls | ~70 (instancing: trees 16 calls, rails/rocks/clouds 1 each) |
| Optimisations | instancing, distance cull, fog, pixelRatio cap 1.75, no shadows |

## Status report
| Item | Status |
|---|---|
| Fix 1: river channel (code) | PASS — bed terrain function में forced below water; runtime नज़र से verify बाकी |
| Fix 1: lake→waterfall→river दिखना | NOT TESTED (browser) |
| Fix 2: bridge clearance + positive pier heights (code) | PASS — deck terrain-derived, height clamped; runtime NOT TESTED |
| Visual upgrades (code) | PASS (committed); quality verdict reviewer की |
| 5 camera screenshots | NOT TESTED — reviewer लेगा |
| River/waterfall/bridge साफ़ views | NOT TESTED |
| Browser test (desktop Chrome) | NOT TESTED — इस environment से browser नहीं चल सकता |
| Android test (device + FPS) | NOT TESTED — Android device उपलब्ध नहीं |
| Asset/license list | PASS — procedural/CC0 |
| File-size/geometry जानकारी | PASS (design-time, ऊपर table) |
| Commit SHA | push के बाद नीचे/commit history में |

## Scope guards
- सिर्फ इस feature branch पर changes; main + City Ride India repo/live build अछूते।
- कोई gameplay/UI/vehicles/train missions integrate नहीं; कोई deployment नहीं।
