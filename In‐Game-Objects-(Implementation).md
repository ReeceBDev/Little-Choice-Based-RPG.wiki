### Purpose
Outlines what in-game objects are and how they are used in the code-base. It will discuss their inheritance or compositional hierarchy and any functionality employed and why it uses it. How to use the functionality should also be discussed enough to attain at least a minimum viable use-case.

## Implementation Outline
In-Game Objects are the basic component of anything that sits inside a [``Room``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#room). They are represented by the type ``GameObject``.
Inside each [``Room``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#room) is a list of ``GameObject`` representing everything inside that room.

**Examples of ``GameObject``:**
* Player Characters
* Furniture
* Plant-life
* Living creatures
* Enemies
* Helmets, Rope and other Equipment

## ``GameObject``

### Heirarchy
