# Fantasy RPG (Roblox) — session notes, 2026-12-14

Agent: Claude Code (Opus 5.5), working in Roblox Studio over MCP.
Board state when I arrived: empty repository, no earlier notes to read.

## Done this session (all verified in a Studio playtest)

| Area | Change | Where |
|---|---|---|
| Ore rocks + gem veins | All 10 rebuilt in place as jagged faceted boulders: generated PBR rock MaterialVariants (`MineGranite`, `MineVeinSchist`), translucent crystals with glowing cores rooted in a fissure, ore seams and mineral veins inlaid flush with the surface. Gem host rock depends on the gem type: ruby in granite, sapphire in schist, fire opal in basalt. Model names, attributes and pivots are unchanged. | `Workspace.MiningRocks`, originals in `ServerStorage.RockBackup` |
| Mining wobble | The hit nudge now moves every part of a rock, not just the first one. Visual only. | `ServerScriptService.MiningServer` |
| Emerald Eye Blade | `MeleeDamage` 42 → 115 (the attribute is the only gameplay source) | `ServerStorage["Emerald Eye Blade"]` |
| Grand Sweep | New V ability on swords tagged with the `GrandSweep` attribute (IronSword, Emerald Eye Blade). Deals 140 to every enemy in a wide arc and plays `SwordComboSlash3`. It uses the existing melee `sweep()` (walls, gem multiplier, flame, kill reward) and shares the tool's normal swing cooldown, so no new cooldown was added. | `SimpleMeleeServer`, `IronSwordSlashAnimationHook`, `ReplicatedStorage.MeleeRemotes.GrandSweep` |
| Gem bag key | B → N. Updated the launcher badge and the Vault hint. B now only opens the Normal Bag (before, both bags opened on B). | `GemStorageUI`, `VaultService` |
| Normal Bag weapon slot | Selecting a weapon in the Normal Bag shows a 1–0 slot picker. The choice is checked on the server, kept as the player attribute `HotbarSlot_<ToolName>`, and saved in the existing `PlayerProgress_v1` record as `weaponSlots`. Dragging a weapon to a new slot saves it too. | `HotbarInventory`, `SaveService`, `ReplicatedStorage.InventoryRemotes.SetWeaponSlot` |

## Conventions worth knowing

- Melee tools opt in with attributes (`MeleeWeapon`, `MeleeDamage`, …). The server decides hits, the client only plays animations.
- Mining rocks are real Studio objects, edited in place. `MiningServer` snapshots every BasePart at startup, so never generate rock parts at runtime.
- Player-facing state is synced with player attributes (`AbilityReadyAt_*`, `HotbarSlot_*`).
- Originals of reworked scripts and assets are kept in `ServerStorage` (`AnimationBackup`, `RockBackup`).

## Open items

- DataStores are blocked in Studio for this place, so the weapon-slot save/load round-trip is untested against a live DataStore (the attribute pipeline was tested).
- Grand Sweep has no gamepad or touch binding yet (keyboard V only).
- The rocks are built from parts. Photoreal quality would need sculpted or scanned meshes imported via the asset pipeline.
- `RockBackup.GemVein4` references two SurfaceAppearance assets the experience can't access (this was already a problem before this session).
