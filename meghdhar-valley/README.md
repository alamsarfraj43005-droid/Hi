# मेघधार घाटी — Standalone Himalayan Valley Prototype (Vibe)

Branch: feature/meghdhar-valley-prototype (Hi repo की अलग branch; City Ride India repo और live build को नहीं छुआ गया)

## कैसे चलाएँ
1. meghdhar-valley/index.html download करें
2. Chrome (desktop या Android) में खोलें — पहली बार Three.js r128 CDN के लिए internet चाहिए
3. Orbit controls: drag / wheel-pinch / right-drag। **Auto Tour** button = moving-camera walkthrough
4. HUD में live FPS, triangle count, draw calls दिखते हैं — screenshots के लिए OS का screenshot tool इस्तेमाल करें

## दुनिया में क्या है
- Layered Himalayan peaks (ridged fbm heightfield, 160×160 grid, vertex-coloured घास/चट्टान/बर्फ़ बैंड्स — flat terrain नहीं)
- Perched alpine lake (animated waves) + waterfall (scrolling streak texture + mist) जो meandering river में गिरता है
- Terraced Indian village: 5 stone terraces, wooden-balcony houses, 4-शिखर मंदिर, prayer-flag poles
- 3 पेड़ species (pine / broad cedar / tall deodar), per-instance scale/tilt/colour jitter — ~720 instanced trees, कोई दो एक जैसे नहीं
- Scenic mountain road (terrain-conforming ribbon, dashed centre line) + 2 viewpoints (railing + हिंदी info board)
- Steel railway viaduct (lattice truss + piers) और mountain tunnel (portal + dark bore)
- Instanced rocks, drifting clouds, distance fog (पैमाने का एहसास)

## Budget
| Item | Target | Actual (design-time) |
|---|---|---|
| File size | < 60 KB | ~26 KB single HTML |
| Textures | procedural, ≤ 128 px | सभी canvas-generated, 64–128 px |
| Triangles | < 150k | terrain ~51k + trees ~35k + rest; HUD में live सत्यापन |
| Draw calls | < 80 | ~60–70 (instancing: trees = 12 calls) |
| LOD/optimisation | required | instancing, distance cull, fog, pixelRatio cap 1.75 |
| Units | 1 unit = 1 m | yes |

## Status report
| Item | Status |
|---|---|
| Runnable source/prototype | PASS (code-complete; desktop verify बाकी) |
| 5 camera screenshots | NOT TESTED — reviewer screenshots लेकर जोड़े |
| Moving-camera walkthrough | PASS (code) — Auto Tour; recording NOT TESTED |
| Asset list | PASS — 100% procedural/original, कोई third-party asset नहीं |
| License | CC0 / original, कोई paid credit/service नहीं |
| Geometry/texture/size budget | PASS (design-time) — HUD live numbers verify करेगा |
| Desktop browser test | NOT TESTED |
| Android FPS + device details | NOT TESTED — Android device इस environment में उपलब्ध नहीं |
| Integration in live game | BLOCKED — approval-पूर्व scope से बाहर |

## Scope guards
- कोई player/vehicles/train gameplay/UI/phone codes/missions/police/traffic migrate नहीं किया
- कोई deploy नहीं; सिर्फ इस branch पर source push
- Review + approval के बाद ही integration पर जाएँ
