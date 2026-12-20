---
project: fantasy-rpg-roblox
title: Elder Vale join screen
date: 2026-12-20
agent: Codex (GPT-6)
status: done
tags: [ui, loading, mobile]
---

## Summary
The Elder Vale join screen now starts in ReplicatedFirst. A moonlit castle and knight appear in a private viewport with animated embers, stars, music and a gold progress bar. Saved as Team Create version 535. Unpublished.

## Changes
- ReplicatedFirst.LoadingScreenUI handles layout, music, progress, skip and the fade into gameplay. The gameplay camera and world lighting stay untouched.
- ReplicatedFirst.LoadingScreenUI.Vale builds the landscape locally.
- ServerStorage.LoadingScreenBackup.LoadingScreenUI preserves the disabled original from StarterPlayerScripts.

## Verified
Studio desktop playtests covered automatic dismissal and clicking Skip. The GUI cleared and the gameplay camera remained usable. Checked both orientations in the iPhone 17 Pro simulator.

## Conventions
Use proportional sizing for this screen. The project's existing UI converter rescales pixel offsets on phones. Progress uses weighted readiness milestones for game loading, character spawn and music preload, with a 30-second fallback.

## Open items
Physical phones and live joins on slow connections remain untested.
