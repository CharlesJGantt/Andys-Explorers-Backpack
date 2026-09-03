# Andy's Explorers Backpack 0.6.21

## Campsite Kit cost reworked

The Campsite Kit is now priced against what the camp actually places rather than an arbitrary materials bill.

- **New cost:** 44 Wool Blocks of one color, 3 matching Lanterns, 1 Bed, 1 Campfire, 12 Leather, and 2 Tripwire Hooks.
- Charcoal is no longer required, and leather drops from 64 to 12.
- The 44 wool must all be **one color**. Mixed-color payments no longer craft the kit; the old dominant-color rule is gone. That color is still the permanent tent canvas and bed color.
- The 5 oak fences and the chest the camp places are deliberately not charged for.

## Your lantern, your camp

- The three lanterns you pay become the tent lighting. **Every vanilla lantern is accepted**, including Lantern, Soul Lantern, and all four copper oxidation stages, waxed or unwaxed. All three must match each other.
- Unwaxed copper keeps weathering while the camp stands, and packing up now remembers the stage each of the three lanterns reached, so redeploying keeps the patina instead of resetting to fresh copper. Waxed lanterns do not weather.
- Pack-up accepts any copper stage as the camp's own lantern. Without this a copper camp would eventually refuse to pack up at all, because the block no longer matched what was deployed and camp blocks cannot be broken to put it right.

## The camp no longer eats your builds

Deployment previously placed its blueprint straight onto whatever occupied those cells, deleting the blocks with no drops. The camp now checks every cell it would occupy before placing anything, and refuses without cost if the site is not clear.

- **Cleared:** grass, tall grass, ferns, dry grass, flowers, bushes, dead bush, leaves, pink petals, leaf litter, wildflowers, and snow layers.
- **Refused:** logs, any solid block, liquids, and farmland or crops. The camp will not clear a farm, and it cannot be cut into a tree trunk, though it may clear the canopy above it.
- Every floor block must sit on solid ground, checked cell by cell, so no part of the camp can overhang a ledge or water.
- Refusals name the exact coordinate and the block in the way, and cost you nothing. The kit is not consumed and the camp is not started.
- A site straddling unloaded chunks is refused rather than guessed at.

This should also resolve the intermittent one-block hole some players saw near the camp after deploying. It came from a deployment that overwrote real terrain and then rolled back, turning that block into air. With the occupancy check, that path cannot happen.

## Notes

- Existing camps, kits, chest archives, ownership, colors, and hearth choices are unchanged. Camps deployed before this update keep their plain lanterns and pack up normally.
- Import `Andys_Explorers_Backpack_0.6.21.mcaddon` over the prior version. No reconfiguration is required.
