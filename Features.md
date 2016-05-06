This list does not contain everything within MiNET, as many things that are not on the list are actually implemented, and some of the features on the list are not fully working.

## Features
- [x] Multi-world handling through plugin API.
- [x] Block placements of most blocks. Please report not working blocks (orientation and similar).
- [x] Water and lava physics.
- [x] Entities, Players and PrimedTnT.
- [x] Item entities & drops.
- [x] Items are in to some degree. Bucket, Signs, Doors are implemented. All items that should place blocks, will do so. Most special items implemented. Please report missing items.
- [x] Inventory and hotbar for player.
- [x] Chest inventories (double chests not implemented).
- [x] Armour.
- [x] Crafting.
- [x] Smelting.
- [x] Health management is implemented, but not using armour and damage calculations correctly.
- [x] Plugin development (full support)
- [x] Spawn mobs using Plugin API.
- [ ] Mobs with AI.
- [ ] Pushback on entities.
- [x] Gravity and movement controlled by server (arrows, snowballs, etc).
- [x] Flatland generator.
- [ ] Noise based generator (Works, but still in development).
- [ ] Biomes for Noise based Generator.
- [ ] Rails & Minecarts
- [ ] Boats

## Performance
Currently at 700 simultaneous players within visiable distance of eachother. TPS 10-20ms. Latency around 15ms. Aprox it means 10.000.000 player moves per second handled by the server at 4-600Mbit/s outgoing.

Tested for 5000 player distrubuted over 60 worlds/levels. That is currently the max for the CPU. But this is only at aprox 6mbit/s input, and I've tested it at 25mbit/s input, so will look into how to speed the outgoing up a bit.

Anvil chunkloading is now faster than ever. Thanks to some serious performance enhancements to [fnbt](https://github.com/fragmer/fNbt), pre-caching chunks for the spawn now takes 1.5s where it used to take 20-30s earlier. This will have a huge impact on chunk performance and CPU when running the server with large and complex worlds.