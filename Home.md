![banner2](https://github.com/redwyn7/landspyre/assets/154914383/d0e164ce-a22c-4b39-8d4a-2f3a0723f29a)

*Version 1.0.5*

~ Redwyn

# Mechanics
You may use /hub to return to queue at any time.

***

## Factions
### Hierarchy
> 1. Owner
> 2. Captains
> 3. Members

Your faction is displayed in yellow.

To create a faction, any factionless player can use `/f create [name]`.

The faction can be deleted again by the Owner using `/f delete`.

To join a faction, a Captain or Owner must add you via the `/f add [name]` command.

To leave a faction, you may do so with `/f leave`.

In order to promote a member to Captain, `/f promote [name]` can be used by Captains/Owners.

A captain can be demoted using `/f demote [name]`.

. . .

### Land Points
Chunks are claimed with these, granted to a faction by these methods:
> - Defeating players. (40%-5/point after 3 daily kills)
> - Defeating mobs. (Every 5 mobs, same daily chance/limit)

Your faction's land points may be checked using `/f balance`.

In order to claim a chunk, faction members can use `/f claim` or `/f autoclaim` with the optional argument `core` for captains/owners. The core argument will prevent members from accessing the chunk.

> For example: `/f autoclaim core'.

To disable autoclaim, repeat the command.

Chunks can be unclaimed using `/f unclaim` or `/f autounclaim`, which refunds the land point.

. . .

### Alliances
Owners/captains can execute the domman `/ally [faction]` with the modifiers: `add`, `remove`, or `list`.

Allied factions grant the default permissions of faction membership to each other.

Displayed in green.

. . .

### Enemies
Owners/captains can execute the command `/enemy [faction]` with the modifiers: `add`, `remove`, or `list`.

Enemy factions can't be added as allies by allied factions.

Displayed in red.

. . .

### Nether Beacons
Default beacons have been disabled. Instead, build one out of obsidian and ignite the peak like a portal. This creates a nether beacon that will upkeep claimed chunks within its range. If a claimed chunk is not within range of one, it is unclaimed after 5 minutes and the land point refunded.

A beacon's effects are purchased via XP Levels and only apply to members of the faction that owns it.

### Upkeep
Resources are required for a beacon to continue functioning.
> - Divided into Earth, Wood, and Stone. (chart below)
> - Supplied by adding materials to the beacon's chest GUI.
> - 15% of the total materials built are consumed every 24hrs.
> - If any of the 3 costs are not met, the beacon will disable after 1hr per tier.

![upkeep](https://github.com/redwyn7/landspyre/assets/154914383/ae012f0f-dffa-40f0-951d-be212f43c49b)

### Range
By increasing the pyramid tier of the beacon, its range gets bigger. Unlike vanilla beacons, these are based on a chunk radius around the one occupied by the beacon, like so:
> - Tier 1: 2 chunk radius
> - Tier 2: 3 chunk radius
> - Tier 3: 4 chunk radius
> - Tier 4: 5 chunk radius

![range](https://github.com/redwyn7/landspyre/assets/154914383/8af6e022-0648-439a-becc-06aacb4bd332)

. . .

### Home Points
Generatable supply of points used to grant ownership of a faction chunk to its members.

Chunks with home-owners can only be modified by the home-owner, shared players, Captains, or the Owner.

Sensitive actions such as placing/replacing, lava, TNT, and using flint n' steel are limited to home-owned chunks and core chunks.

Related Commands:
> - `/f grantPoints [player] [amount]` adds points to a player's balance.
> - `/f removePoints [player] [amount]` removes points from a player's balance.
> - `/f protect` claims the current chink as your home. (May be used with auto modifier)
> - `/f unprotect` removes home-ownership of the current chunk. (May be used by Captains/Owners to overwrite protection)
> - `/f share [player]` shares home-ownership with a player. (Management commands are still proprietary to the home-owner)
> - `/f unshare [player]` stops sharing home-ownership with a player.

. . .

## World
### Block Health
Blocks within chunks claimed by a faction may be broken by any non-member/allied player.

These blocks are auto-replaced upon breaking. However, once broken, a temporary `health` value is generated that is sent as a chat message to the player that broke it. Health is stored temporarily according to the the player actively reducing it, however the counter may be transferred to a new player that breaks the active block.

If a player hasn't reduced any health after 2min, the cached value is reset/removed. It is also reset if the active player breaks a different target block.

A block's health is defined by the `Upkeep` category it falls under. `Earth: 125, Wood: 250, Stone: 500`. Any block not mentioned defaults to 125.

Every time a block is broken, it's health value is reduced by `1`.

If TNT is used, health values will reduce by `50`.

. . .

### Death Kick
If a player dies, they're kicked from the network to speed up queue time and enable a lite hardcore survival.

### Combat Logging
When a player is damaged by any kind of entity, they are not allowed to log out or teleport for 15 seconds. If they log out, they are killed automatically. When the damaging entity dies, the combat log resets.

### Boss Bar Compass
The direction a player faces is displayed in a persistent boss bar at the top of screen for quick, easy comms.

### Wilderness Regeneration
Unclaimed chunks, or Wilderness, can only be built on with select blocks. However, at daily server resets they'll regenerate to supply resources. (11:05am UTC)

Valid Blocks:
> - Torches
> - Crafting Tables
> - Furnaces
> - Chests
> - Ender Chests
> - Water/Lava Buckets
> - Signs
> - Wool (any color)

### Wilderness Loot
Chests found in the wilderness grant a randomized drop of useful loot! This can range from potions to TNT to enchanted gear. Items range in power from Common to Rare, Legendary, Godly, and Mythic.

Equipment may be combined in an anvil to stack rarity and enchantments.

These chests will reset alongside the wilderness they're contained in.

### Legacy Chunks
Unclaimed faction chunks retain their upkeep values and will not immediately reset to Wilderness. If a qualified chunk hasn't been visited by a player within the week, it will be reset. (Every Sunday, 12pm UTC)

# Features

***

## Changelog
> - Withers can only be summoned in the Nether.
> - Zombie Pigmen have a 50% chance of dropping raw porkchops instead of rotten flesh.
> - TNT and Creeper-explosions won't damage claimed chunks.
> - Ender pearls cannot be thrown.
> - Diamond armor has been removed.
> - Enchantment tables no longer enchant tools and armor.
> - Redstone signals have been disabled, however hoppers and buttons still function.

## Armor Weight
Player movement speed is reduced by armor type.

## Horse Chests
Players may place a chest on their horse by crouch + right clicking. The same control is used to access it. To remove a chest, hold a stick and do the same thing.

## Offline Growth
All crops will still grow while players are offline.

## Custom Recipes

![recipes](https://github.com/redwyn7/landspyre/assets/154914383/50c27893-a3e4-4def-b4cc-5e3876fe13e2)
