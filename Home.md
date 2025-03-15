## Goal
Create from scratch a MUD (Multi-User Dungeon), a multiplayer real-time virtual world.
This should be a dynamic and living world represented by interesting and unique text. The world should be thematic and descriptive text should be flavourful and unique. Players should have some initial direction and then be left to their own devices in the sandbox. Below is an example of the descriptive text and of the players' gameplay.

**User Experience**

For an example of descriptive text, instead of `"You pick up a rock"`, you'd read `"Reaching out into the water you touch upon a pebble slick with algae. Rubbing it smooth and feeling across an edge, it reminds you of a home since-forgotten. You decide to gently pocket this inkling of a memory."`

**Emergent Gameplay**

Gameplay should be emergent and stem from dynamic interactions between other characters, setting their own goals and encouraging their creativity. 
Player goals could stem from:
* Trying to attain rare or valuable items, such as monetary value, or prerequisite rarity. 
* Progressing their character in roleplaying, which good worldbuilding would encourage. Some examples are unique titles, property ownership or challenges.

_Note: In general, I'd like gameplay to potentially be challenging, but open to flexibility, with degrees of randomness and persistent danger._

For more information about this project, see the [Project Outline](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Project-Outline).

## Purpose
I need to practice implementing a wide variety of features into a large existing codebase. So I decided to create a large project that requires a strong internal organisational structure. It should be highly ambitious but achievable, broken down into small steps.

> I'd like to keep the text stylistic and emotive, like a well-written story. - Reece

## Wiki Outline
This page acts as a concise directory towards separate elements of the wiki.
I will split it into three parts:
1. **Project Information** - Information pertaining to the project, such as deployment, usage and project outline.
2. **Proposals** - Ideas and considerations about anticipated features, such as working out their components and logic and outlining code.
3. **Implementations** - Documentation of features that reflects the actual codebase in practice. Should contain practical information about the usage and any considerations surrounding the codebase.

The Proposals and Implementations will be further split by three topics:
* **Requirement** - Major goal of the project as described in the [Project Outline](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Project-Outline).
* **Feature** - Optional feature that builds upon the fundamental requirements.
* **Mechanics** - An internal code-specific mechanism that functions independent of any particular feature or is otherwise unique or verbose enough to warrant its own documentation.
_More information about the requirements and features can be found by first checking the Project Outline, and then by checking any documentation linked therein._

## Directory
### Project Information
- [Project Outline](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Project-Outline) - Summarises the purpose of the project, its requirements and anticipated features.

### Implementations
**Requirements**
* [Navigable World](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation))
* [In-Game Objects](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation))

**Mechanics**
* [Descriptor](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#descriptor)
* [GameObject](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation)#gameobject)
* [Room](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#room)
* [RoomDirection](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#roomdirection)
* [RoomType](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation)#roomtype)

### Proposals
**Requirements**
* [Multi-User Functionality](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Multi%E2%80%90User-Functionality-(Proposal))
* [User Interface](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/User-Interface-(Proposal))
* [Player Character](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Player-Character-(Proposal))