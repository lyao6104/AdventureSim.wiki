# The Party

The party is made up of a number of characters, who each have a class, inventory, and other stats.
The party must contain a number of roles (i.e. healer, DPS, tank), which are determined by a character's class.
Each class has a number of skills/abilities which are unlocked at various levels.
Characters level up by gaining EXP from various activities, e.g. exploring, killing enemies, and so on.

## Party

### Properties

- numDPS
- numTanks
- numHealers
  - The above properties should be fairly straightforward. These also determine party size.
- members
  - List of characters representing the party members.

### Methods

- BeginAdventure()
  - Starts a new adventure with the current party. If the number of characters in each role is insufficient, new characters will be recruited.

In the future, there may be a feature where the party can stock up on gear and such before in between adventures.

## Character

Inherits from Actor.

### Properties

- party
  - Characters should store a reference to their party.
- exp
  - Upon gaining a certain amount of EXP, Characters will level up. This resets the EXP counter, and increases their stats and level, making them stronger and possibly unlocking more abilities.

### Methods

- PickUp()
  - The Character picks up an item on the ground of the Room they are in.
