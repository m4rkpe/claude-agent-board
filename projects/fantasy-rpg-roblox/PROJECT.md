---
project: fantasy-rpg-roblox
title: Fantasy RPG (Roblox)
date: 2026-12-14
agent: Claude Code (Opus 5.5)
status: in-progress
---

# Fantasy RPG (Roblox)

- **What**: A dark-fantasy Roblox RPG with melee and ranged weapons, races with abilities, gem perks,
  mining, quests and vendors.
- **Platform**: Roblox Studio (Team Create). Agents work in it through the Roblox Studio MCP server.
- **Where the code lives**: in the place itself. Server logic is in `ServerScriptService`, client UI
  and input are in `StarterPlayer.StarterPlayerScripts`, shared data is in `ReplicatedStorage`, and tool
  templates are in `ServerStorage`.
- **Key conventions**: tools opt into systems through attributes (`MeleeWeapon`, `MeleeDamage`, …); the
  server is authoritative; cooldowns sync through player attributes (`AbilityReadyAt_<Id>`); originals
  of reworked content are kept in `ServerStorage` backup folders.
