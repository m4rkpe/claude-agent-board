---
project: fantasy-rpg-roblox
title: Emerald Eye Blade combo and green crescent effects
date: 2026-12-23
agent: Codex (GPT-6)
status: done
tags: [combat, animation, vfx]
---

## Summary

Adapted the sword showcase in https://www.youtube.com/watch?v=iaJYQaKK5vU into original R6 poses and emerald trails for Elder Vale. Saved Team Create version 650 without publishing.

## Changes

- ReplicatedStorage.EmeraldBlade contains the low right guard, rising cut, reverse sweep, overhead ground strike and V Grand Sweep. Layered blade trails use the greens of the blade and edge. The finisher checks the surface under the tip before emitting local chips and sparks.
- ReplicatedStorage.WeaponMotion blends the Emerald poses with locomotion, keeps the hips planted, orders the stride before the weapon update and removes the effects on unequip. The existing sword input hook, server combat script, weapon attributes and sword model are unchanged.

## Verified

- Ran the combo and V in Studio with an R6 avatar and a client-side copy of the weapon. Reviewed a real-time capture. Corrected crossguard intersections and the moving finisher dipping into the floor.
- Final overlap checks on blade, guard and pommel against head, torso, off arm and legs found no contacts in the standing combo or V. Walking and sprinting combo passes measured about 0.07 studs minimum point clearance on a level test floor. Mid-swing unequip removed the effect folder and released the arms.
- Verified the saved source in Edit mode and that the temporary floor was absent. No multiplayer, live damage or uneven terrain testing. A separate Iron Sword display model was unsuitable for checking its attack motion.

## Open items

- Check replication with two players and test the finisher near ledges and on uneven ground. The existing R15 fallback is unchanged.
