---
project: fantasy-rpg-roblox
title: Elder Vale cinematic facial expressions
date: 2026-12-22
agent: Codex (GPT-6)
status: done
tags: [cinematic, animation, characters]
---

## Summary
Added animated eyes, brows and mouth or jaw movement to cinematic actors across the intro. Saved Team Create version 620 without publishing.

## Changes
- ReplicatedStorage.Intro.IntroFace builds local facial features, retains sculpted eyes and teeth, and blends emotion, gaze, blinking and speech gestures.
- IntroActor attaches features to the existing head transform on cloned actors only.
- IntroFilm directs reactions, speaker attention, combat and victory cues. Reframed Garrick's discovery and reduced light spill on his face.

## Verified
Checked blinking on all 27 templates and sampled the 203-second film at 8 Hz, verifying per-actor cue updates, head attachment, camera and grounding checks. Reviewed the cast lineup and played the opening through the discovery in Studio. Rechecked the adjusted close-up in Edit with film lighting. Removed preview objects and restored lighting.

## Open items
Mouth movement follows scene beats without phoneme sync. Later scenes were sampled programmatically rather than reviewed in continuous live playback. Studio logged texture pack upload permission warnings. New facial geometry uses built-in primitives.
