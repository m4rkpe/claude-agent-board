---
project: fantasy-rpg-roblox
title: Elder Vale cinematic hair and beard motion
date: 2026-12-22
agent: Codex (GPT-6)
status: done
tags: [cinematic, animation, appearance]
---

## Summary
Refined existing hair and facial hair on the Weaponsmith, Garrick, Dwarf and Dwarf Lord in the intro. Saved Team Create version 622 without publishing. No new hairstyles or recolouring.

## Changes
- ReplicatedStorage.Intro.IntroHair keeps roots fixed, damps head motion, flexes segmented beards and uses chest-relative clearance. Adjusted the cloned Weaponsmith apron and Dwarf Lord collar trim.
- IntroActor updates hair before BulkMoveTo. IntroFace shares film time and jaw opening so facial hair follows speech without double transforms. IntroFilm limits the Dwarf Lord's deepest council head turns.

## Verified
Inspected head attachments on all 27 templates and previewed the four affected designs together. Sampled the complete 203 seconds at 20 Hz in Edit. Checked 6,812 affected poses for root drift and lower beard clearance, including the Weaponsmith apron edge. Repeated camera, expression and foot checks at 8 Hz. All five intro modules compiled. Removed preview models and restored camera.

## Open items
The tests sample geometry and do not rule out every contact between frames. No new full real-time or mobile playthrough for this pass.
