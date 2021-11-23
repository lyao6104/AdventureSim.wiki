# Common

Documentation for concepts and classes common to both Dungeons and Parties.

## Actor

The Actor class should handle both Characters and Enemies.

### Properties

- maxHealth
- curHealth
  - Actors die when curHealth reaches zero.
- maxMana
- curMana
  - Mana is requred to use magical abilities.
- maxStamina
- curStamina
  - Stamina is required to use physical abilities.
- level
  - Level determines what abilities are unlocked for an Actor.
- damageModifiers
  - Certain types of damage will be affected by these damage modifiers.
  - Will probably be implemented as some kind of class or struct.
- inventory
  - Items in an Actor's inventory are dropped on death.
- class
  - An Actor's class, which determines what abilities they have.
- target
  - Another Actor representing the current Actor's target.

### Methods

- Attack()
  - This Actor performs a basic attack on their target, doing damage if it hits.
- UseAbility()
  - This Actor uses a random ability on their target.

## Item

### Properties

- name
  - Text representing the Item's name.
- type
  - Text representing what kind of Item it is.
  - Will probably be text, not an enum because of how JSON works in Unity.
