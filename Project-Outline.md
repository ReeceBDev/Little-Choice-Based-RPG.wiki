### Purpose
I need to practice implementing a wide variety of features into a large existing codebase.
So I decided to create a large project that requires a strong internal organisational structure.
It should be highly ambitious but achievable, broken down into small steps.

## Objective
To create a multi-user text-based role-playing game.
This means that a user is given a text-description that represents a situation unfolding within a world.
They may then interact with this situation at any point from a variety of options.

> I'd like to keep the text stylistic and emotive, like a well-written story. - Reece

In game development terminology, this environment should be:
* **Living** - Characters move around and interact with each other and the world, without human intervention.
* **Open-world** - The environment is mostly freely navigable by the user. Scripted or detailed locations may then be placed around this larger world.
* **Sandbox** - Items act independently of each other. This means players can choose to use them to interact with the environment freely.

`Note:
I'd especially like everything that happens in this world to have cause and reason.
For example, if logically a boulder needs to be moved to atop a hill, I'd like something to push it there.`
I'm not afraid of creating complex solutions. For example, maybe my hill needs its own Sisyphus.


### Requirements
Essential functionality that pertains to the fundamental objective.
All of these requirements build a basic structure for additional features to operate within.

| Requirement | Description | Page |
| :--- | :--- | :---: |
| Navigable World | Collection of independent locations that are interconnected and freely traversable. This imitates kilometre grids on a map. | [Link](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Navigable-World-(Implementation))
| User Interface | Shows a description of the location, and send commands back. Can present information or sub-menus, i.e. player status. | [Link](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/User-Interface-(Proposal))
| In-Game Objects | Items and characters in the world, ranging from furniture to birds. Described within each area for the player. Interactable. | [Link](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/In%E2%80%90Game-Objects-(Implementation))
| Player Character | A game object unique to each user. Provides the basis for what the user interface targets for searching for information and sending commands. Interacts with in-game objects. For example, a player character with their full senses will be able to pick up lightweight items. | [Link](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Player-Character-(Proposal))
| Inventory System | In-game objects on the player character. These objects go where the player goes and can be picked up or put down. |
| Interaction System | A list of choices become available to the player, so that they may decide to go. They may use this to interact with their inventory or game objects around them.
| World Generation | The creation of unique rooms and objects within them. May be partly automated with preconfigured options. |
| Persistent World-State | Permanence for the location of in-game objects and the state of the navigable world. Saves everything, even players.
| Multi-User Functionality | Simultaneous access to several users of the application at once, each with their own player character and interaction tools. | [Link](https://github.com/ReeceBDev/Little-Choice-Based-RPG/wiki/Multi%E2%80%90User-Functionality-(Proposal))

_Each requirement is chronologically ordered after its prerequisite requirements. So a description could talk about a requirement that is above it._

## Additional Features
Optional content that enhances the user experience. 

These features are split into two sub-categories:
* Functionality, additions to the code-base that the game runs and relies on.
* Gameplay, additional content for players within the game.

Since these are not essential, each feature listed here may be ignored. However, each feature will present an additional challenge that I'd like to tackle.
> The challenge of building these systems is itself my goal. - Reece

### Functionality
* Characters - `In-world characters that perform actions themselves.`
* Conversable Characters - `Lets users talk to and subsequently interact conversationally with characters.`
* Combat Descriptions - `Dynamic combat descriptions that dramatically represents combat to the player.`

### Gameplay
* Trader Characters - `Player characters can buy and sell objects from shops.`
* Resource Gathering - `Items are harvestable from game objects around the world.` `For example, an apple can be taken from an apple-tree, which might re-grow. Or the tree could be chopped down, for wood. The tree itself, however, is not pick-up-able.` **`Hence, the tree provides resources.`**

