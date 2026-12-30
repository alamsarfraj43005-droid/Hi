# City Ride India — New World Workshop

This repository is the independent world-building workspace for the next City Ride India environment.

## Goal
Build and review a beautiful, large-scale, stylized-realistic Indian Himalayan open-world environment before migrating any existing game vehicles, player systems, UI, or gameplay.

## Workflow
1. Design and document the world.
2. Build a standalone environment prototype.
3. Review screenshots, a moving-camera preview, technical stats, and performance evidence.
4. Approve the world.
5. Only then plan migration into the main City Ride India game.

## Project rules
- Do not modify the live game or its repository from this workspace.
- Do not migrate existing vehicles, player, UI, phone codes, missions, police, or traffic before world approval.
- Use original assets or assets with clearly documented licenses.
- No paid credits, paid services, or deployment without explicit approval.
- Report status honestly as PASS, FAIL, BLOCKED, or NOT TESTED.
- A screenshot is not proof of runtime compatibility; provide a runnable prototype and test evidence.
- Target Three.js r128 and low-end Android devices.
- World scale convention: 1 unit = 1 metre; model forward convention: +Z; ground pivot at y=0 where applicable.

## Current world direction
The first candidate is **Meghdhar Valley (मेघधार घाटी)**: a fictional Indian Himalayan valley with large mountain masses, a high-altitude lake, waterfall and connected river, terraced village, cedar forest, scenic roads, viewpoints, and a steel railway bridge/tunnel.

See `docs/meghdhar-valley-world-blueprint.md` and `docs/acceptance-checklist.md`.

## Status
Design workspace initialized. Environment implementation and Android performance are not yet verified.
