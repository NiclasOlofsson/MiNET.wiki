To create a new chest:

1. Create a Chest Block.
1. Create and place a Chest Block Entity on same coordinates.

Then, on interaction:

1. On UseItem..
1. Send ContainerOpenPacket.
1. Send ContainerSetContentPacket.
1. Send TileEntityPackage.

When content change in the chest:

1. Handle ContainerSetSlot for chest
1. Handle ContainerSetSlot for player

When done:

1. Handle ContainerClose for chest.

