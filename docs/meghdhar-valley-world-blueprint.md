# Meghdhar Valley — World Blueprint v1

**Project:** Independent world prototype for City Ride India (kept separate from the game repository)  
**Status:** Design baseline — not implemented or performance-tested  
**Visual target:** Stylized-realistic, natural materials, monumental scale; never toy-like low-poly.

## 1. World identity
A fictional Indian Himalayan valley called **Meghdhar Valley (मेघधार घाटी)**. The world should feel like a real place with a strong sense of scale, layered depth, believable terrain, and a memorable silhouette.

## 2. Composition
Use a broad valley basin framed by several distinct mountain ranges rather than repeated pyramid-shaped hills.

- **North / far background:** tall snow-capped range with varied ridgelines and atmospheric distance layers.
- **Northeast:** elevated alpine lake (Neel taal / नीलताल), with an irregular shoreline and rocky slopes.
- **East slope:** visible waterfall descending from the lake outlet into the main river system. The watercourse must be continuous and physically connected.
- **Centre:** winding river through the valley floor, with gravel banks, bends, shallow sections, and a few natural crossings.
- **West / mid-slope:** terraced village with clustered houses following the contours, retaining walls, footpaths, small fields, and a central gathering space.
- **South:** narrower gorge where the river and road pass between steep rock faces.
- **Southeast:** steel railway bridge crossing the gorge and entering a mountain tunnel. Keep railway geometry visually legible and integrated into terrain.
- **Forest zones:** cedar/pine groups at varied elevations, with clearings and sparse vegetation near exposed rock and high alpine areas.

## 3. Terrain and scale
- Initial prototype footprint: approximately 1.6 km × 1.6 km; horizon mountains may extend visually beyond the playable footprint.
- Use broad terrain forms first: valley floor, shoulders, ridges, cliffs, lake basin, gorge.
- Avoid uniform slopes, repeated mountain meshes, flat grid-like village placement, and abrupt terrain seams.
- Provide a readable road route with switchbacks and safe shoulders; roads should follow contours rather than cut unnaturally through slopes.
- Use layered atmospheric fog to separate foreground, midground, and distant mountain ranges.

## 4. Signature views
1. **Valley reveal:** entering from the south and seeing the full basin and distant snowy skyline.
2. **Lake overlook:** elevated view across Neel taal, with waterfall outlet visible.
3. **Village terrace:** view across clustered hillside homes and fields, with the river far below.
4. **Gorge crossing:** road and steel railway bridge visible at different elevations.
5. **Waterfall foot:** riverbank view looking back up toward the waterfall and mountain wall.

## 5. Environment materials and lighting
Use restrained, natural palettes: weathered grey/brown rock, varied evergreen greens, alpine grass, earthy soil, muted roof materials, and water that reflects the sky without looking like a flat blue strip. Use a coherent sun direction and soft atmospheric depth. Avoid excessive saturation, plastic gloss, and obvious repeated textures.

## 6. Prototype order
1. Terrain silhouette and valley composition.
2. Lake, waterfall, and continuous river.
3. Main road and gorge crossing.
4. Village blockout fitted to terrain contours.
5. Forest masses, rocks, grass, and secondary details.
6. Railway bridge and tunnel.
7. Lighting, fog, water polish, and optimization.

## 7. Technical targets
- Browser-based Three.js r128 compatibility.
- Low-end Android is the target; keep geometry, draw calls, texture memory, and shader complexity controlled.
- Use instancing/shared materials where practical; use LOD or impostors for distant vegetation and terrain details.
- Keep a clear separation between the playable terrain and distant visual backdrop.
- No external paid assets, credits, services, or deployment without explicit approval.
- Record actual FPS/device/browser only when measured. Otherwise mark **NOT TESTED**.

## 8. Out of scope until world approval
Do not add or migrate the existing game's player, vehicles, train gameplay, UI, virtual phone, dial codes, missions, police chase, traffic, or NPC systems. This repository is the independent environment workshop only.

## 9. Definition of a reviewable first preview
- Runnable standalone browser prototype with source files.
- At least five screenshots from the signature views above.
- A short moving-camera capture or clear statement that it is not yet available.
- Terrain/world dimensions and approximate triangle/draw-call/texture statistics.
- Three.js r128 loading result.
- Android test result, or **NOT TESTED**.
- Clear PASS / FAIL / BLOCKED / NOT TESTED status for each requirement.
