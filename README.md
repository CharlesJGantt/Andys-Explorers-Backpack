# Andy's Explorers Backpack

![Andy's Explorers Backpack hero artwork](Andys-Explorers-Backpack-Hero-16x9.png)

Andy's Explorers Backpack is a survival-first modular backpack add-on for Minecraft Bedrock 26.40+. Equip it in the off-hand, deploy it as a real chest-style container, and expand it from 27 to 72 slots while preserving complete native ItemStack data—including filled Shulker Boxes.

**Current release:** 0.6.20  
**Download:** [Andys_Explorers_Backpack_0.6.20.mcaddon](Andys_Explorers_Backpack_0.6.20.mcaddon)  
**SHA-256:** `7D0782FDCCD6A6798634926CFB93766F7C14A2F073B27B883C8FCC4D7839F09C`

## Highlights

- 27, 36, 45, 54, 63, and 72-slot Main Storage tiers
- A separately tabbed Bulk Storage Roll equal to Main capacity
- Filled-Shulker-safe storage, placement, migration, death deployment, and recovery
- Sorting, Owner Lock, Magnet, Vacuum, and Stockpile modules
- Five physical Bulk Filter slots for Bulk-priority routing
- Twelve restricted travel and workstation pockets
- Natural leather plus sixteen dye families and optional Glow Stitching
- Persistent normal-death deployment and optional fire/lava protection
- Recovery Locator with an automatically removed Recovery Compass
- Nine-slot Camping compartment with a vanilla Bed, Campfire, expedition supplies, and a reusable color-matched Campsite Kit
- Polished in-game Explorer's Guidebook and operator World Settings

## Crafting

| Bundle | Leather | Bundle |
|---|---|---|
| Bundle | Tripwire Hook | Bundle |
| Bundle | Leather | Bundle |

## Installation

1. Download the official `.mcaddon` from this GitHub release or the official CurseForge project.
2. Open it with Minecraft Bedrock and wait for both packs to import.
3. Activate **Andy's Explorers Backpack** under the world's Behavior Packs. Verify that its linked Resource Pack is also active.
4. Use Minecraft Bedrock 26.40 or newer and back up important worlds before installing or updating add-ons.

## Essential Rules

- The backpack occupies the off-hand slot; a shield and backpack cannot be equipped together.
- On an ordinary death, it deploys persistently at the death location with its contents.
- Netherite reinforcement protects that deployed backpack from fire and lava.
- Void loss or permanent destruction removes the physical backpack and its contents.
- Permanent upgrades and settings survive loss, but a newly crafted replacement starts empty.
- Full storage never authorizes Magnet or Vacuum to delete an item; rejected stacks remain in the world.
- The campsite is an original add-on-authored travel camp, not a copied vanilla Abandoned Camp.
- The Campsite Kit lives in its dedicated Camping pocket. Its tall intact tent uses the dominant wool color paid, includes a functional native bed, chest, and three lanterns, and packs up through its campfire only after safe block validation.
- The campsite chest is owner-linked storage. Its contents are archived on pack-up and returned inside the chest on the owner's next deployment, matching Andy's Portable Campsite; nothing moves into backpack storage and nothing drops on the ground.
- A recovered Campsite Kit is verified and archived in that pocket before pack-up reports success; inventory and feet are safe fallbacks if the pocket cannot be persisted.
- Expedition & Recovery includes a guarded Restore Missing Kit action for saves affected by earlier beta builds.
- The Camping tab gives the Campsite Kit its own labeled third row and actual kit silhouette, separate from Bed, food, fuel, journal, bucket, and Campfire supplies.

The signed in-game Explorer's Guidebook contains every unlock cost and usage instruction across native Bedrock book pages. The complete public feature reference and troubleshooting guide are also available on the official CurseForge project page.

## 0.6.20 Campsite Chest Parity

- The campsite chest keeps its own contents. Pack-up archives the chest and everything inside it to the owner, and that cargo returns inside the chest on the next deployment.
- Pack-up no longer routes chest stacks into backpack storage, no longer needs free Main or Bulk capacity, and no longer requires the backpack in the off-hand.
- Nothing drops on the ground during pack-up, and the chest no longer has to be emptied first.
- Pack-up is still refused when a temporary camp piece was changed, and is now also refused when the chest cannot be emptied safely, which happens if a player-placed chest is set against the campsite chest to form one large chest.
- This brings the built-in campsite to full parity with the standalone Andy's Portable Campsite add-on. Each edition keeps its own separate cargo archive if both are installed.
- Items moved into backpack storage by earlier versions stay where they are.
- Storage tiers, modules, pockets, Bulk Filters, recovery, camp geometry, and Comforting Campfires hearth compatibility are unchanged.

## 0.6.18 Comforting Campfires Compatibility

- Added optional Andy's Comforting Campfires compatibility to the built-in Campsite Kit, matching the contract Comforting Campfires 0.1.10 documents.
- The Campsite Kit unlock also requires one Campfire, Soul Campfire, Comforting Campfire, Comforting Soul Campfire, Hearthfire Campfire, or Hearthfire Soul Campfire. Whichever is actually paid becomes the tent's permanent hearth.
- A Comforting or Hearthfire hearth is registered with Comforting Campfires on deployment and unregistered before pack-up removes the block. Both calls are wrapped safely, so the camp works whether or not that add-on is installed.
- Community Comfort tiers are not accepted, matching Comforting Campfires' own portable-lifecycle limits.

## 0.6.17 Campsite Tent Pole

- Moved all three stacked center fence supports one block back onto the first floor block inside the tent opening.
- The supports now form the intended center tent pole rather than sitting too far forward with the exterior lantern posts.
- Backpack storage, modules, campsite cargo, campfire position, and recipes are unchanged.

## 0.6.15 Storage Tabs

- Storage tabs now match the modules you have unlocked: Main only, Main + Bulk, Main + Camping, or all three.
- Bulk Storage and Camping pages are created only after those modules are unlocked, so tab labels and pages stay in sync.
- The backpack opens on Main Storage with correctly numbered tab controls.
- Storage contents, upgrades, campsite, recovery, and other gameplay are unchanged. Import this build over 0.6.10; no reconfiguration is required.

## 0.6.10 Initial Release

- Native guide pages are kept within Bedrock's page limits so the signed Explorer's Guidebook can be created correctly.
- An older guide is preserved until its replacement has been constructed successfully.
- Campsite pack-up verifies and archives the returned kit before reporting success.
- **Restore Missing Kit** repairs saves affected by the earlier beta return bug after checking current player storage and confirming that no campsite is deployed.
- The Campsite Kit no longer occupies the campfire-style supply position; it has a dedicated labeled third-row pocket.
- Campsites use Bedrock's actual placed block identifier, `minecraft:bed`, rather than invalid color-specific bed item identifiers that caused the entire placement transaction to roll back.
- Redundant custom tab-label overlays were removed so Bedrock's native tab text no longer overlaps in fresh worlds.
- Each tab now owns exactly one correctly sized label; no doubled or blank tab headings.
- Camp pack-up automatically resumes after hidden backpack storage restoration and handles native paired-bed cleanup safely.
- The Camping utility row once again includes a dedicated Campfire pocket, appended without shifting existing Camping contents.
- Main Storage, Bulk Storage, and Camping captions use the polished inset alignment from the earlier working interface.

## Support and Creator

Created and published by **AndyTheMakerMC**.

- Website: [AndyTheMakerMC.xyz](https://AndyTheMakerMC.xyz)
- YouTube: [@AndyTheMakerMC](https://www.youtube.com/@AndyTheMakerMC)
- Twitch: [@AndyTheMakerMC](https://twitch.tv/AndyTheMakerMC)
- X: [@AndyTheMakerMC](https://x.com/AndyTheMakerMC)
- TikTok: [@AndyTheMakerMC](https://www.tiktok.com/@AndyTheMakerMC)
- Instagram: [@AndyTheMakerMC](https://www.instagram.com/AndyTheMakerMC)
- Support: [Ko-fi](https://ko-fi.com/andythemaker)

## Usage Permission and License

Players may use the official, unmodified add-on in personal worlds, multiplayer worlds, Realms, and servers. Content creators may use, review, and showcase the official, unmodified add-on in original gameplay content, including monetized videos and livestreams. Credit and an official project link are appreciated.

**All Rights Reserved. Copyright © 2026 Andy / AndyTheMakerMC.**

No permission is granted to offer the add-on as a separate download or to modify, translate, adapt, decompile, disassemble, reverse engineer, extract, repackage, mirror, rehost, resell, sublicense, redistribute, or reuse the add-on or its original project content.

The resource pack retains the bundled MIT notice for the attributed WearableBackpacks geometry and UV-layout foundation. That third-party portion remains governed by its own license; original Andy's Explorers Backpack content remains All Rights Reserved.

The promotional artwork is original AI-assisted concept artwork and is not an in-game screenshot. Minecraft is a trademark of Microsoft Corporation. This project is not affiliated with or endorsed by Microsoft or Mojang Studios.
