Not-an-all-covering-list. Many things not on the list actually works, and some on the list are not fully implemented.

- [x] Block placements of most blocks. Please report not working blocks (orientation and similar)
- [x] Entities, Players and PrimedTnT are working.
- [x] Item entities & drops.
- [x] Items are in to some degree. Bucket, Signs, Doors are implemented. All items that should place blocks, will do so. Most special items implemented.
- [x] Inventory and hotbar for player.
- [x] Chest inventories.
- [x] Crafting.
- [x] Smelting.
- [x] Health management is implemented for water and fire. Player to Player damage is working, however armor is ignored and damage values for most some items are not implemented yet.
- [x] Plugins (supported in the code. NO tutorials available, but sample project in the code. A lot of functionality can already be implemented through a plugin at this time, and we keep adding more.)
- [ ] Mobs
- [ ] Pushback on entities.
- [ ] Gravity and movement controlled by server.
- [x] Flatland generator.
- [ ] Noise based generator (Works, but still in development).
- [ ] Biomes for Noise based Generator.
 
Performance currently at 700 simultaneous players within visiable distance of eachother. TPS 10-20ms. Latency around 15ms. Aprox it means 10.000.000 player moves per second handled by the server at 4-600Mbit/s outgoing.

