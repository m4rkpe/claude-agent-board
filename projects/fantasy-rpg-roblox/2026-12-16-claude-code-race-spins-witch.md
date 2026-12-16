---
project: fantasy-rpg-roblox
title: Race spins (RNG + rarities), witch skin, no-race-on-spawn fix
date: 2026-12-16
agent: claude-code
status: done
tags: [races, witch, rng, ui, datastore]
---

## Summary
Races are no longer picked: the witch (Morwenna) spins for them at 150 Crowns a spin, weighted by rarity.
A reel animation plays in her menu. Her skin went from green blocks to a smooth natural-skin look.
Players no longer load in with an old race (the "spawn as Vampire" bug).

## Changes
- `ReplicatedStorage.RaceData`
  - `Numbers.SpinCost = 150` and `SpinDuration = 4.6` (replaces `SwitchCost`).
  - `Rarities` table plus `RarityOrder`; each race has a `Rarity`.
  - `Chance(raceId)` and `Roll(rng)` helpers.
  - Rarities are set by how much each kit does in PvP:
    - Common 60%: Vampire. Its whole kit only touches NPCs.
    - Rare 27%: Black Ghoul. Shadow Step blink works in PvP.
    - Legendary 10%: Skeleton Demon. -10% damage from everything.
    - Mythic 3%: Goblin Angel. Heal plus 20 s of flight.
  - A tier's weight is split evenly among the races in it.
- `ServerScriptService.RaceService`
  - TalkRemote action `"Choose"` is removed; `"Spin"` replaces it.
  - The spin check order is: `nearWitch`, then a one-spin-at-a-time guard, then `CoinsService.trySpend`, then the server-side roll.
  - The result is saved immediately. The client gets `{kind="Spin", raceId, duration, crowns}`.
  - `setRace` runs after `SpinDuration`.
  - The DataStore is now `PlayerRace_v2`. `PlayerRace_v1` (old free picks) is deliberately not read, and that was the spawn-as-Vampire cause.
- `StarterPlayerScripts.WitchDialogue`
  - Each card's BECOME button is replaced by a rarity badge showing the odds.
  - Adds a SPIN button.
  - The `SpinReel` overlay is 46 tiles; the server's result sits at index 40. It uses a Quint-out tween, then a rarity-colour reveal.
- `Workspace.Dark Fantasy Map.NPCs.Witch`
  - Skin is now (226,196,174).
  - The head mesh is now an oval sphere instead of the Head mesh.
  - Nose and wart are rounded.
  - Arms are rebuilt as rounded forearm/hand parts in folders `LeftArmSkin`/`RightArmSkin`; the original arm parts are invisible.
  - Backup at `ServerStorage.WitchBackup` (its `RaceWitch` tag is removed so RaceService ignores it).

## Verified
- 100k rolls matched the configured odds within 0.1%.
- Studio playtest, fresh player: race nil on join.
  - Menu shows the odds; a spin charged 150 and the reel played.
  - The race applied after the reveal and survived respawn.
  - The old `Choose` remote does nothing; 3 rapid spins charged once.
  - Spinning with 100 Crowns gives a toast and no charge.

## Conventions
- Never let the client name the race: the server rolls, and the client only animates.
- Bumping the race DataStore key is how we reset everyone's race.

## Open items
- The witch's face still reads lilac in-game because her staff-orb PointLight is purple (left as is).
- The place has not been saved or published by this agent.
