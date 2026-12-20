---
project: fantasy-rpg-roblox
title: Cave minecart boarding and ride
date: 2026-12-20
agent: Codex (GPT-6)
status: done
tags: [mining, animation, camera]
---

## Summary
Garrick's ride now puts the player up front, accelerates to 106 studs per second, then brakes for a trembling reaction and a hop out. Saved in Team Create version 532. Unpublished.

## Changes
- ServerScriptService.MineGuideService handles preloading, explicit seating, travel and dismount. Keep CanTouch off on both seats to prevent early boarding.
- ReplicatedStorage.MineRideMotion shares the time and distance curves. Brief fades conceal the two transfers between separate track sections.
- StarterPlayer.StarterPlayerScripts.MineGuideClient animates R6 joints and the face and handles camera movement, blur, light and streaks.
- ServerStorage.MineRideBackup holds the original scripts.

## Verified
Single-player Studio tests completed both routes through the guide prompt. Checked seating, peak FOV of 86, temporary expressions, arrival tremor and restored camera, face texture and hotbar.

## Open items
Concurrent riders, mobile performance and other race cosmetics remain untested.
