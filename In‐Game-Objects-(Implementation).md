### Purpose
Outlines what in-game objects are and how they are used in the code-base. It will discuss their inheritance or compositional hierarchy and any functionality employed and why it uses it. How to use the functionality should also be discussed enough to attain at least a minimum viable use-case.

## Implementation Outline
In-Game Objects are the basic component of anything that sits inside a [``Room``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#room). They are represented by the type [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject).
Inside each [``Room``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#room) is a list of [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject) representing everything inside that room.

**Examples of [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject):**
* Player Characters
* Furniture
* Plant-life
* Living creatures
* Enemies
* Helmets, Rope and other Equipment

## ``GameObject``

### Hierarchy


``GameObject``'s are split in to three categories:
1. [Conceptual](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#conceptual-gameobject) - ``Base object types that must be inherited from to form a`` [``Physical``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#physical-gameobject) ``object.``
2. [Immaterial](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#immaterial-gameobject) - ``Objects that don't have any physical bearing in the world, but are still used to provide a technical function.``
3. [Physical](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#physical-gameobject) - ``Real, visible objects that exist in the game environment.``

_GameObject itself is a 'Conceptual' entity, since it is the root parent that all other objects must inherit from._

## ``Conceptual`` [``(GameObject)``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject)
Each ``Conceptual`` is a child of [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject). ``Conceptual``'s must be inherited from to form a [``Physical``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#physical-gameobject) object.
Each ``Conceptual`` contains unique functions or features, such as providing descriptions to the player, or having the capability to move.
Because ``Conceptual``'s have different use cases, they usually inherit from eachother.
A ``Conceptual`` type must be marked as 'Abstract'.

_Note: ``Conceptual`` object types can inherit from other ``Conceptual`` types._

### Hierarchy 
* ``GameObject`` - The base type of all other classes.
* Descriptive Derivatives
  * ``DescriptiveObject`` - Provides a from-afar ``generic`` description and an up-close ``inspect`` description.
* Interactions
  * ``EquippableObject`` - Equip and unequip functions for use by the player.
* Weightbearing Derivatives
  * ``LivingCreature`` - Provides health and the ``isAlive`` property.
  * ``MovingObject`` - Movement functionality.
  * ``WeightbearingObject`` - Gives an object strength and lets it carry other objects.

## ``Immaterial`` [``(GameObject)``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject)
An ``Immaterial`` represents any object that doesn't physically exist in the game-environment. They provide functions for the room or code-base.
Each ``Immaterial`` child object is a child of the base ``Immaterial`` class, which is itself a child of [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject). Because they inherit directly from [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject), they have no descriptors or additional functionality. 

Each ``Immaterial`` child class contains a unique property named ``isImmaterial`` set to `True`. They are otherwise entirely custom coded.
This unique property allows other functionality across the codebase to know to exclude these objects from functions that would usually apply to all physical objects within a room.

_Note: Every ``Immaterial`` child class **must inherit** from the ``Immaterial`` class._

### Hierarchy 
* Immaterial - The base class for all other ``Immaterial``. Contains the ``isImmaterial`` property.
* Transition
  * [``RoomDirection``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#roomdirection) 

### More Information:
More information is available about the following classes on different pages:
* Page: Navigable World - [``RoomDirection``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#roomdirection) 

## ``Physical`` [``(GameObject)``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject)
A ``Physical`` represents anything that physically exists in the game-environment. This ranges from furniture, fauna, equipment and even the users' player characters themselves. They can be decorative, practical or ascribed additional functionality from the [``Conceptual``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#conceptual-gameobject) they inherit from.

Each ``Physical`` is a child of a [``Conceptual``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#conceptual-gameobject) that best describes its use case. Every [``Conceptual``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#conceptual-gameobject) is itself a child of [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject).
They may also inherit from each other, such as specific models of helmet all being inherited from a base helmet class.

_Note: Every ``Physical`` child class **must at some point inherit** from a [``Conceptual``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#conceptual-gameobject)._

### Hierarchy 
* Equippables
  * Armour
    * ``Helmet``
    * Helmets
      * ``RustingHelmet``
      * ``DavodianMKIHelmet``
* Furniture
  * ``Chair``
* Living
  * Players
    * ``Player``
* Plants
  * ``Tree``