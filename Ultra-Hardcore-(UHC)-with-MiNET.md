Notes on the Minecraft vanilla features required for UHC. Using MiNET for UHC will require a new game mode specifically implemented by the server since hardcore mode is not provided by the client. This page is about the work necessary to implement this new "hardcore" game mode.

# Health
Natural regeneration is disabled and only way of regen is from eating golden apples. Damage should be a bit more when on hardcore too.

BUG - Client regen: https://bugs.mojang.com/browse/MCPE-20507?filter=-2

# Hunger
Nothing special about hunger, other than it doesn't provide regeneration of health. This is handled by the new game mode switch to "hardcore".

# Block handling (break, place)
Could be nice using block ticking for grass spread (shelter UHC players). Not implemented.

Implemented farming of wheat, carrot, potato and beetroot. Includes farmland dynamics. Only cheat is for growing crops in a row that is used for fastest possible growth, but rarely used (never seen it). Missing implementation for pumpkins and melons since they are a bit different to the other crops.

Growing trees might . be a thing.

# Crafting
Missing: Nothing known.

# Smelting
Even tho this works well in MiNET already, it is very common for UHC servers to implement auto-smelt on both ores as well as food. There is no auto-smelt mode currently in MiNET.

# Enchanting
Missing: Nothing known.

# (status) Effects
Missing: Nothing known.

# Mobs, general
Death animation is not working. Makes it look strange when you kill them.

Fall damage for mobs would be good to have, but is not really a thing.

# Friendly & passive mobs
UHC on MCPC vanilla servers usually disable movements for mobs in order to improve performance. Hence, players are used to non-vanilla behavior and dump mobs. These mobs are essentially a source for food.

MiNET can spawn mobs based on vanilla ruleset (biomes, etc). No AI implemented, but to provide a better game experience a simple "stroll, do something, stroll.." AI will be implemented.

# Hostile mobs
Hostile mobs can be seen as essential to UHC and in many regards not. As you yet undecided if the AI required for fight will be implemented.

Maps have mob-spawners. Implement them (block entities) so players can harvest them. Make sure loot chests generate loot too.

# TODO:
- BUG: Regenerate issues because the client in part does it client-side.

# Nether

Nether is a thing in UHC, but so few venture there it's not going to be implemented in a first version at all. Needs to rethink levels and dimensions in order to deal with this. Might do a "nether level" switch at some point. Should be too hard to implement, but not a priority.
