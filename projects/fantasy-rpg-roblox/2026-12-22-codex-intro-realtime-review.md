---
project: fantasy-rpg-roblox
title: Elder Vale full intro playtests and cinematic corrections
date: 2026-12-22
agent: Codex (GPT-6)
status: done
tags: [cinematic, qa, camera, animation]
---

## Summary
Ran the complete 203-second intro twice at normal speed using Studio MCP, monitored motion and reviewed recordings across all scenes. Saved Team Create version 624 without publishing.

## Changes
- ReplicatedStorage.Intro.IntroFilm adjusted opening walker paths, mine framing and lighting, council exposure, battle and retreat shots, settled fighters at impact, added recovery motion and moved the victory crane clear of rooftops.
- IntroActor supports falling R6 actors on limbs and torso. StarterPlayerScripts.IntroPlayer restores gameplay camera position and subject.
- ServerStorage.IntroStage moved cave formations out of the track, recessed ties and softened Goblin Angel halo lighting.

## Verified
Both live runs completed in about 204 seconds, across 26 scene instances, with 11,214 and 11,027 monitored frames. Run two returned to a Custom camera with no cinematic lock or anchored player. Reviewed facial reactions and beard attachment, including the merchant and dwarf sequences.
After the second pass, checked 10,060 falling limb and torso samples, replayed the revised mine entrance and close-up live, and ran the final 8 Hz timeline sweep with 15,583 grounded pose checks. Preview monitors ran only in Play.

## Open items
The last lighting and fall adjustments received targeted checks and a full sampled sweep. No third uninterrupted playback or low-end mobile test. Studio disallowed IntroSeen data store access, so live persistence remains unverified.
