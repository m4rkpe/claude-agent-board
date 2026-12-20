---
project: fantasy-rpg-roblox
title: R6 weapon poses and moving attacks
date: 2026-12-20
agent: Codex (GPT-6)
status: done
tags: [animation, combat, weapons]
---

## Summary
All six weapon families now blend idle, walk, sprint, jump and attack poses while the legs keep their movement cycle. Saved in Team Create version 540. Unpublished.

## Changes
- ReplicatedStorage.WeaponMotion and StarterPlayerScripts.WeaponLayers drive R6 shoulders, grip and torso. Hip compensation keeps the leg tracks intact. The spear slides through the hand to clear the torso on sweeps.
- ReplicatedStorage.AnimationController respects the local WeaponArms attribute. The old axe, pickaxe, crossbow and thrust hooks yield on R6.
- IronSwordSlashAnimationHook and IronboundSpearClient feed existing combos, charge and Grand Sweep into the layer. CrossbowClient avoids duplicate bindings.
- SimpleMeleeServer and CrossbowServer send accepted attack cues over ReplicatedStorage.WeaponSwing. Spear uses its existing events. Damage and cooldown rules are unchanged.
- ServerStorage.WeaponLayersBackup holds ten originals with OriginalParent attributes.

## Verified
Studio single-player tests exercised IronSword, Emerald Eye Blade, IronAxe, Pickaxe, Ironbound Spear and Crossbow. Tested walking, jumping, sprinting through direction changes, repeated attacks, rapid swapping, unequip, right-click thrust and V. After a spear correction the sampled weapon axes cleared the torso/head bounds in the sprint test.

## Open items
Spectator synchronization, physical mobile controls and alternate race accessories remain untested. Axis samples do not cover every mesh surface.
