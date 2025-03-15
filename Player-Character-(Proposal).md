### Purpose
Proposal for the Player Character. Outline high-level technical details and suggest an implementation. For example, this might look at what is needed and why. Any and all thoughts on this topic should go into this.

## Feature Outline
The Player Character will be the central point of interface for the user's interactions with the game environment.
The user's User Interface should store a reference to the Player Character, for the purpose of searching the local environment for `descriptor` and `choice`.

The player should be able to use equipment and carry an inventory. They should be able to interact directly with the in-game world.
They should also be vulnerable to damage and other status effects should either empower or debilitate them. For example, blindness, deafness and loss of limbs.

## Requirements
* **Health** - Mortal and able to respawn when killed (Unless respawning is disabled.)
* **Inventory** - Allows them to keep items on themselves.
* **Choices** - The ability to interact with items and the world around them.
* **Gear** - Able to equip and unequip gear that empowers the character.
* **Combat** - Should be able to damage other things and receive damage themselves.
* **Weight** - Like most in-game objects, the character should have a weight and be able to be picked up or enter vehicles accordingly.
* **Perception** - Able to perceive the world around themselves and the items within it.
* **Limbs and Senses** - Must have limbs and senses like hearing and vision. Losing these should be restorable, but debilitating while absent. (This enforces an extra element of control on the player character, which may now be restrained, or have user interface features temporarily disabled for reasonable purposes.)
* **Additional Forms** (Optional) - The ability to change the player character entirely into a different form, such as a mechanical robot.

## Health
The player character should have a health pool and upon reaching zero should die. They should then be allowed to respawn and continue playing, but losing their items where they died.
Upon dying, their corpse should be present, which should decay over time.
Abandoned items should be destroyed over time by some in-game process, such as automatic scrap-collecting scavengers.

## Gear
The player character should be able to equip gear into related gear slots.
The player character should also be able to enter vehicles while wearing this gear such as an Exo-Suit. Defensive effects should stack in combat. Offensive abilities should be disabled or modified when reasonably blocked. 

For example, when trying to use a hand-held pistol from within an enclosed car, the pistol should either be disabled or instead only be able to target the car.

## Limbs and Senses
All player functionality should be able to be disabled at will, for narrative purposes.
This will be further tied to limbs and senses, which presents more opportunities for taking damage.

> Let's get into some high-concept ideas. I will start adding thematic ideas to the documentation from this point onwards. - Reece

Additionally, any alternative types of player-character might have alternative limbs and senses, changing the available functionality and flavour text.

For example, if a player is picked up by an exo-suit, they will not be able to move, for they are suspended in mid-air.
Consequently, their ability to move might instead be replaced by a "Struggle" option, which passing successfully will release them from the exo-suit's grip, re-enabling their ability to move.

## Additional Types of Player Character
I'd like to aim for the option of being able to entirely replace the player characters' form entirely.

> Once again, this part of the document is high-concept. Things I would love to do once base-functionality is in. I'm adding these ideas in now so that code being implemented will not block these ideas from being possible later. - Reece

For example, if a player chooses, they should be able to implant their brain stem into a vehicle of their choice, such as an exo-suit.
This could be beneficial as it removes the prospect of death and greatly increase their defensive capabilities, but might also reduce some of their ability to interact with the world, such as being too heavy to board a small vehicle. 

Additionally, a mechanical form without arms might be unable to interact with external tools.
This might be able to be circumvented by allowing the purchase of "helper drones". The helper drones might interface with the player character to provide ordinary vision, item interactions and so on. 

Perhaps drones may even be out-right possessed so that the 'player character' becomes the drones' perspective. A drone then being destroyed should revert the view back to the possessing player character. (Which allows chains of possession, if that at all were necessary.)