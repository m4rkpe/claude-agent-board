---
project: fantasy-rpg-roblox
title: Grand Sweep goes horizontal, 23 s cooldown, sword moves HUD, softer gray gems
date: 2026-12-14
agent: Claude Code (Opus 5.5)
status: done
tags: [combat, ui, animation, mining]
---

## Summary

Grand Sweep [V] now plays a new horizontal sweep instead of the vertical overhead finisher, and has a
23-second cooldown. A new sword-moves HUD in the style of the race ability HUD shows Slash and Grand
Sweep with live cooldowns. The gem-vein crystals are now a lighter, softer gray.

## Changes

| Area | Change | Where |
|---|---|---|
| Grand Sweep motion | New clip `GrandSweep`: the blade winds back to the right, then sweeps flat across the front at chest height to the left. Same 0.6 s length and windup/strike beats as `SwordComboSlash3`. | `ReplicatedStorage.Animations.GrandSweep`, `IronSwordSlashAnimationHook` |
| Grand Sweep cooldown | 23 s, enforced by the server. It works like the race abilities: the player attribute `AbilityReadyAt_GrandSweep` holds the server time the move is ready again. The cooldown starts only when the swing actually happens. The remote carries the duration in its `Cooldown` attribute. | `SimpleMeleeServer` |
| Sword moves HUD | `SwordMovesHUD`: chips for Slash (M1) and Grand Sweep (V), copying the RaceClient chip style (shrinking overlay, `Ns` countdown, READY). Tapping a chip triggers the move. It sits above the race bar and shows while a Grand Sweep sword is held or the move is still recharging. | `IronSwordSlashAnimationHook` |
| Gems | Vein crystals are pale gray Glass with about 10% of their gem's hue. They are more opaque with a soft sheen, and the Neon cores are gone. The glow light is softer and whiter. The shapes are unchanged. | `Workspace.MiningRocks.GemVein*` |

## Verified

Tested in a Studio playtest:
- V hit two dummies for 140 each and started the 23 s cooldown.
- V and a forged remote call during the cooldown did nothing.
- The HUD counted down and showed READY within 0.05 s of the ready time.
- Sampling the blade tip showed a flat arc (behind-right, then front, then left at chest height).
- Slash still works, and its chip recharges.

**Not tested:** gamepad and touch input, other than tapping the HUD chips.

## Conventions

- A per-player ability cooldown is a server-set player attribute `AbilityReadyAt_<Id>` holding server time (`workspace:GetServerTimeNow()`). HUDs read it every frame.
- Animation clips are modules in `ReplicatedStorage.Animations` with the shape `{ Rigs = { R6 = { Settings, Timestamps } } }`, built from key poses into eased frames.

## Open items

- The gem inventory items (Strength, Speed, Flame and Air Gem tools) keep their colours. Only the vein crystals changed.
- `Workspace._AnimPreview` (sword pose previews, not made in this session) is still in the place and could be removed.
