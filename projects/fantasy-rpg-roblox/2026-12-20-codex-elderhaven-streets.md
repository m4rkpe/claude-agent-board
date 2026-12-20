---
project: fantasy-rpg-roblox
title: Elderhaven streets, shop signs and pedestrian clearance
date: 2026-12-20
agent: Codex (GPT-6)
status: done
tags: [spawn, environment, navigation, shops]
---

## Summary
Rebuilt nine paved routes in Elderhaven and cleared their edges. Shop signs now sit below the gable windows and use larger Fondamento lettering and separate trade emblems. Saved to Roblox Team Create as version 550. Unpublished.

## Changes
- Workspace.Elderhaven.High Street contains Roadbed and Edging. Rounded turns use overlapping spans and offset curbs. Two circular inlays connect the forks. The outer trails continue in terrain.
- Street Furniture groups each bench, lantern and direction board separately. Moved flowerbeds, trees, a market stall and a torch. Changed 43 grass voxels to Ground near the paving.
- Guild Signs contains the Armorer shield, Merchant coin and Weaponsmith crossed swords. Disabled the underground VendorSign billboard in SpearVendor.VendorShop. The talk prompt and purchase logic are unchanged.
- MaterialService.Elderhaven Finishes uses six locally scaled variants from the project's SteaveTech texture pack. No global material overrides. Studio material generation failed, so no new texture uploads were used.
- ServerStorage.ElderhavenStreetsBackup holds the prior street, removed props and signs, a disabled VendorShop copy and GrassCells. The latter stores one-based voxel indices for a 4-stud grid from (-132,-4,-164) to (132,8,68). Moved models or parts carry StreetOrigin where applicable. The folder is a partial backup.

## Verified
- Checked sightlines in Studio from the square, route approaches and counters. All three shop names and the minecart board were clear on their approaches. Some cross-town angles obscure the Open Plains and North Bridge boards.
- Sampled nine lines across the road widths at half-stud intervals or closer. All 10,089 rays hit paving or Compass Court. No visible collidable prop overlaps remained in the street clearance scan.
- In Play, server pathfinding without jumping succeeded from spawn to all three shops, training yard, minecart guide, west pass, both bridge approaches, north gate and mill. Client PromptShown fired at all three vendors.

## Open items
Purchases, mobile legibility and multiplayer streaming were not tested.
