---
project: fantasy-rpg-roblox
title: Elder Vale intro readiness, wardrobe and movement checks
date: 2026-12-22
agent: Codex (GPT-6)
status: done
tags: [loading, cinematic, animation]
---

## Summary
The join screen waits for intro preparation with a normal ten-second minimum for viewers. Saved Team Create version 618 without publishing.

## Changes
- ReplicatedFirst.LoadingScreenUI and StarterPlayerScripts.IntroPlayer coordinate readiness, stage frame zero and preload the opening, cast, weapons, sets and score with a retry and bounded wait.
- ReplicatedStorage.Intro.IntroActor and IntroFilm account for local paving and seat support, retain socket positions, reroute walkers and armies, and ease the cameras and shot changes.
- ServerStorage.IntroStage adjusts cast clothing and armor fit, sign visibility and tabletop fire sizes.

## Verified
Live Studio playthrough reached gameplay with camera restored, no cinematic lock or GUI and an unanchored character. All four wardrobe texture IDs loaded successfully. Final Edit tests covered 27 clothed templates in 864 walk/sprint poses, 1,625 timeline samples and 15,583 grounded poses. Checked camera clearance and selected building intersections. Final framing, formation and socket adjustments were tested in Edit after live playback started.

## Open items
Studio data store access was disabled, so returning-player persistence was not tested. Sampled geometry checks do not cover every cloth or weapon contact. Slow devices and cold network caches remain untested.
