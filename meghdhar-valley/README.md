# मेघधार घाटी — Prototype v3 (Lake/Waterfall/River + Railway Bridge Fix)

Branch: feature/meghdhar-valley-prototype · File: meghdhar-valley/index.html · Three.js r128 · 1 unit = 1 m · पिछला commit: 4226f9c

## v3 Fix 1 — Lake → Waterfall → River
समस्या: lake disc (centre -195, radius 85, east edge -110) river की शुरुआत (-132) के ऊपर तक फैली थी; river (y 4.0) lake (y 10.5) के नीचे छिप सकती थी।
- Lake disc अब centre x=-204, radius 63 — east edge ठीक waterfall lip (x=-141) पर खत्म। Lake के नीचे अब कोई river segment नहीं।
- पूरी chain: lake (10.5 m, animated waves) → lip notch (terrain carve) → 2-layer waterfall (x=-140.5, 18 m चौड़ा) → plunge pool (y 4.45, animated) → river (y 4.0, flowing texture, x=-116 से आगे)।
- पानी कभी terrain के अंदर नहीं: riverbed terrain function में ही 2.3 m पर forced (पानी से 1.7 m नीचे)।
- Height drop: 10.5 → 4.45 → 4.0 — natural cascade feel।

## v3 Fix 2 — Railway bridge
समस्या: deck height सिर्फ centreline (x=140) sample करती थी; east peak cluster (32 m) crossing के नीचे आ गया था (deck 54.8 m हो जाता)।
- Bridge अब असली gorge पर: x=-30, span 64 m — banks ~23.5 m, riverbed 2.3 m (~21 m गहरी घाटी), deck 29 m।
- Deck height अब पूरी 5 m width (x = BX-2.5, BX, BX+2.5) × 2 m z-steps पर sample।
- हर pier/abutment अपने 2.2×2.4 m footprint के corners sample करके ground से anchored; height clamp ≥ 1.5 m; foundation block हर pier के नीचे। कोई pier हवा में या terrain में गायब नहीं।
- नया viewpoint: "जलप्रपात, नदी और रेल वायाडक्ट" (x=-30, road)।

## Camera views (Auto Tour built-in)
1. Wide panoramic, 2. Lake surface, 3. Waterfall face close-up, 4. Plunge pool + river start, 5. Village, 6. Bridge north side, 7. Bridge south side, 8. Tunnel approach — screenshots के लिए तैयार स्थितियाँ।

## Asset source / license
100% procedural (canvas textures, parametric geometry) — original, CC0, कोई third-party asset नहीं, कोई paid service/credit नहीं।

## Budget (design-time)
| Item | Value |
|---|---|
| File size | ~30 KB single HTML |
| Textures | procedural canvas, 32–128 px |
| Triangles | ~100–110k (HUD live सत्यापन) |
| Draw calls | ~70 |
| Optimisations | instancing, distance cull, fog, pixelRatio cap 1.75, no shadows |

## Status report
| Item | Status |
|---|---|
| Fix 1: lake/river overlap (code + numeric check) | PASS — lake edge -141 < river start -116; riverbed 2.3 < water 4.0 पूरे route पर |
| Fix 1: visual connection (browser) | NOT TESTED |
| Fix 2: full-width clearance sampling (code + numeric check) | PASS — deck 29 m = max terrain 23.5 + 5.5 clearance; min pier length 4.4 m positive |
| Fix 2: piers grounded (visual, browser) | NOT TESTED |
| 3 water angles + 2 bridge sides + panorama (tour positions) | PASS (defined) — screenshots NOT TESTED |
| 5 वास्तविक screenshots | NOT TESTED — reviewer लेगा (इस environment में browser/render उपलब्ध नहीं) |
| Desktop browser test | NOT TESTED |
| Android test (device + FPS) | NOT TESTED |
| Scope guards | PASS — सिर्फ इसी branch; main + City Ride India अछूते; Claude के work में कोई दखल नहीं; no gameplay, no deploy, no paid service |
