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
- description
  - Some flavour text for the item.
- type
  - Text representing what kind of Item it is.
- tags
  - List of strings to better identify item purposes and such.
- dropOnDeath
  - Whether an Item will be dropped on the ground once the Actor carrying it dies. Defaults to true.

## Equipment

Abstract class inheriting from Item.

Contains information relevant to Weapons and Armour.

### Properties

- level
  - Equipment level should give an impression of how strong a piece of equipment is.
  - Equipment cannot be used by Actors below this level.
- allowedRaces
  - Only the specified races can equip this item. Leave empty to allow all.
  - Useful for monster or beast "weapons" and so on.
- damageModifiers
  - A set of DamageModifiers that determine weapon or armour strength against specific damage types.
  - Strength is multiplied against all of these to determine actual strength.
  - Values do not necessarily add up to 100%. For example, a weapon with 5 strength with 100% heat damage and 100% magic damage could do 5 heat damage and 5 magic damage to a target.

## Weapon

Inherits from Equipment.

### Properties

- weaponStrength
  - Determines weapon damage.
- criticalChance
  - Determines the chance of a critical hit.
- accuracy
  - Chance that an attack made with this weapon will hit the target, assuming no other modifiers are applied. Should range from 0 to 1.

## Armour

Inherits from Equipment.

### Properties

- armourStrength
  - Determines damage reduction.
- criticalResistance
  - Chance to turn an attack that would otherwise be a critical hit into a regular hit. For balance reasons, should probably be lower than a comparable weapon's critical chance.
