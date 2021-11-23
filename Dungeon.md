# The Dungeon

A dungeon consists of several rooms that are connected to each other.
This network of rooms should eventually lead to an "end" room that is also marked as an exit. This end room contains the "final boss" of a dungeon, which is an enemy that is much stronger than usual.

Each dungeon room may also contain loot and a number of enemies for the party to fight. This combat should be handled by some separate controller.

## Dungeon

The Dungeon class should be fairly straightforward; it's mainly just a container for its rooms.

### Properties

- rooms
  - A list of the Dungeon's Rooms.

## Room

### Properties

- id
  - Numerical ID of the room that is unique to each dungeon.
- name
  - Text representing the name of the room. e.g. something like "Ruined Entryway", or "Warden's Redoubt" and so on.
- connections
  - List of other Rooms (represented by ID) that this room is connected to.
- possibleEnemies
  - List of possible Enemies that may appear in the room.
- possibleLoot
  - List of possible Items that may appear in the room.
- currentEnemies
  - List of enemies remaining in the room.
- groundItems
  - Items on the ground that may be picked up by Characters.
