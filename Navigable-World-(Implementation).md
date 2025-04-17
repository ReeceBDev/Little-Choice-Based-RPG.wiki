### Purpose
The document talks about how the navigable world is implemented in the existing code-base to hit the required functionality. It will discuss any functionality employed and why it uses it. How to use the functionality should also be included to attain at least a minimum viable use-case.

## Implementation Outline
1. **Breaking up the world.** The world is broken up into small grids. These grids connect together to form one greater map (similar to how maps represent kilometres).
2. **Representing that space** - Each of these grids are called 'Rooms'. Rooms represent any shape or volume of space. They must remain local to the player's ability to interact with the immediate space.
3. **Using that Space** - Players can get a description of these rooms using multiple [``descriptor``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#descriptor).
Players and moving objects are able to navigate between these rooms using [``RoomDirection``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-%28Implementation%29/#roomdirection).

> Room comes from the nomenclature of old-school text-based games

## ``Room``

Notably, rooms contain:
* A **list of Game Objects** within that room - ``For example, trees, rocks and even birds are listed here.``
* **Some properties** that make the room unique - ``Importantly, a RoomType, a RoomID and a Name.``
* **A way to navigate** to other rooms - ``Each room must contain at least one RoomDirection, which points to another room.``
* **Descriptors** - ``A series of bits of text that describe the room and its contents. These may change dynamically with the rooms' contents.``
* **Custom code** - ``Changes the room, such as spawning items, enemies, or changing the rooms' descriptor``.

_For more information on the Room's class, you can view the class diagram at the bottom of this page._

### Navigation

To navigate between rooms, an object must inherit from ``MovingObject``.
``MovingObject`` exposes the movement functionality.

This movement functionality can navigate to another room by its ``RoomID``.
The movement method is ``Move(uint destinationRoomID)``
A ``RoomID`` is usually retrieved from any of the room's [``RoomDirection``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-%28Implementation%29/#roomdirection).

## ``RoomType``
Labels the type of a room within a set range of known values common to all rooms.
These labels refer to the terrain. For example, if the land is Arid versus Forest.

## ``Descriptor``

The player receives a description of a room. This is made up of a variety of ``descriptor``.
Descriptors are pieces of text that describe the scene unfolding before the player.

Each ``descriptor`` is given a ``priority``. If two descriptors talk about the same [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject), then whichever has the higher ``priority`` is the only one that is used of the two.

Each ``descriptor`` contains a variety of conditions that relate to the state of known [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject) within the room.
If the state matches, the ``descriptor`` is valid and its description will be considered for return.

**Example Implementation**

In the following example:
* If a tree is on fire, the descriptor might read "You see a tree on fire!". 
* If the tree has burned down, the descriptor would now read "You see a burnt tree stump." 

| Priority | Description | Object States |
| :---: | :--- | :--- |
| P. 1 | "You see a burnt tree stump." | Requires: Tree, burned, with ID 001 |
| P. 2 | "You see a tree with leaves." | Requires: Tree, with ID 001. |

_The lower the number, the higher the priority._

## ``RoomDirection``
Inside each room is at least one ``RoomDirection``. This is an [Immaterial](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#immaterial-gameobject)-derived [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject).
The ``RoomDirection`` points towards a different room's ``RoomID``.

Each ``RoomDirection`` contains a description that is read out when the player travels along it, named ``TravelDescriptor``.

An ``ObjectID`` may be associated with the ``RoomDirection``. This hides the ``RoomDirection`` inside that ``ObjectID``, and may only be called by that ``ObjectID``.
The [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject) must be specifically coded to contain a ``RoomDirection`` interaction.

**Example Implementation**

If a door is responsible for the transition between two rooms, it can be associated with a ``RoomDirection``.
This way, the player doesn't see the ``RoomDirection``'s travel choice directly. Instead, they only see the door. 
Using the door lets them walk through and travel to the new room. 

This means you can deny access to a ``RoomDirection`` by associating a door and keeping the door closed. Maybe, even lock the door.
Alternatively, the door could itself reveal the usual travel ``Choice`` when open, and hide it again when closed. 

### Player Navigation
When a player enters a room, they are added to its list of [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject).
The player's User Interface will check every [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject) in the room to see if it contains any ``Choice``.
When a ``RoomDirection`` is found, the user interface displays its ``Choice`` as an option. The player can then select this ``choice`` to automatically give their movement method a destination.

![](https://github.com/ReeceBDev/Little-Choice-Based-RPG/blob/master/Wiki%20Images/Room%20class%20diagram.png)

_Class diagram of [``Room``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#room) and its related struct, [``RoomType``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#roomtype). The [``Immaterial``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#immaterial-gameobject)-derived [``GameObject``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject) named [``'RoomDirection'``](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-%28Implementation%29/#roomdirection) is highlighted in red._