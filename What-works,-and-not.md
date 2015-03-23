Not-an-all-covering-list. Many things not on the list actually works, and some on the list are not fully implemented.

## Features
- [x] Multi-world handling through plugin API.
- [x] Block placements of most blocks. Please report not working blocks (orientation and similar).
- [x] Water and lava physics.
- [x] Entities, Players and PrimedTnT are working.
- [x] Item entities & drops.
- [x] Items are in to some degree. Bucket, Signs, Doors are implemented. All items that should place blocks, will do so. Most special items implemented.
- [x] Inventory and hotbar for player.
- [x] Chest inventories.
- [x] Armour.
- [x] Crafting.
- [x] Smelting.
- [x] Health management is implemented for water and fire. Player to Player damage is working, however armor is ignored and damage values for most some items are not implemented yet.
- [x] Plugin development (full support)
- [ ] Mobs
- [ ] Pushback on entities.
- [ ] Gravity and movement controlled by server (arrows, snowballs, etc).
- [x] Flatland generator.
- [ ] Noise based generator (Works, but still in development).
- [ ] Biomes for Noise based Generator.
 
## Performance
Currently at 700 simultaneous players within visiable distance of eachother. TPS 10-20ms. Latency around 15ms. Aprox it means 10.000.000 player moves per second handled by the server at 4-600Mbit/s outgoing.

Tested for 5000 player distrubuted over 60 worlds/levels. That is currently the max for the CPU. But this is only at aprox 6mbit/s input, and I've tested it at 25mbit/s input, so will look into how to speed the outgoing up a bit.

