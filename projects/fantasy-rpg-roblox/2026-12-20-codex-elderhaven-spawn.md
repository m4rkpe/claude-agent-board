---
project: fantasy-rpg-roblox
title: Elderhaven starting island rebuild
date: 2026-12-20
agent: Codex (GPT-6)
status: done
tags: [world, spawn, terrain, lighting]
---

## Summary
The starting island now has a town called Elderhaven around the original spawn. Compass Court connects to the existing shops, training yard, minecart station, bridges and west pass. Saved in Team Create version 543. Unpublished.

## Changes
- Workspace.Elderhaven contains the fountain, nine decorative houses, four watchtowers, market stalls, a windmill, paved streets, signs, landscaping and trail lanterns. The original vendor NPCs and shop models remain at their existing locations.
- Workspace.Terrain replaces the flat grass and sand base with hills, roads and shore. Edited voxel bounds are X -408 to 460, Y -28 to 76, Z -640 to 608.
- StarterPlayerScripts.ElderhavenLight blends the local lighting into late afternoon. ElderhavenDetails animates the mill sails and Heartstone as those models stream in.
- ServerStorage.SpawnIslandBackup holds the old base, paths and inactive MushroomMineEntrance. Follow the east road to Garrick for the active ride. Existing roof pieces have OldFrame, OldColor and OldMaterial attributes. One relocated torch has OldFrame.

## Verified
Studio playtest confirmed spawning on the compass, walking to the three shop areas, crossing the north bridge and entering South Crossing. Server pathfinding without jumps found routes to the training yard, minecart guide, windmill, both bridge approaches and west pass. Checked both moving landmarks. Increased sign draw distance after the test.

## Open items
Purchases, low-end mobile performance and multiplayer streaming were not tested. The backup folder alone does not undo terrain changes. Preserve separately placed trees and the adjacent Open Plains terrain in future edits.
