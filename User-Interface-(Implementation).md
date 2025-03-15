### Purpose
Outlines what functionality User Interface provides and how it is laid out. Considers variations in the User Interface's design, including stylistic effects. Will talk about how the User Interface engages with the rest of the code-base. Functionally using the user interface should also be discussed enough to attain at least a minimum viable use-case.

> This implementation is incomplete. Some content will be marked as **(Proposal)** and outline planned functionality in _italics_.

## Implementation Outline
The User Interface outputs information relevant to the player's character location, condition and status. It also receives information about what options and `Choice`'s the user can perform and lists them for the user. The user can then select an option for execution by the User Interface.

The User Interface can display in different ways depending on its use case. This is implemented using the Strategy Pattern. Each strategy is referred to as a User interface `Style`.

User Interface Styles:
* `Explore` - Describes the existing room and its contents. Provides a list of available 'Choice''s. Let's the user choose one. Executes that 'Choice.'
* `Interact` **(Proposal)** - _Should give players a list of `Choice`'s to do with an particular in-game object if there is no obvious default action._
* `Inventory` **(Proposal)** - _Should display the players' current inventory, weight and weight limit. Should be able to span multiple pages. Allows players to select an item that they carry and interact with it further using the `Interaction Style`._
* `Main Menu` **(Proposal)** - _Should display upon launching the game. Shows the current player account. Lets users continue as their last-played character or create a new character. If not logged in, lets players log in or play as a guest. The log in option should transition to the Authentication screen._

**Handling Options and `Choice`** **(Proposal)**

_Each style will generate its own list of options. These options may be created for each Choice.
The options are internal to the User Interface, while each `Choice` is found from the existing in-game environment and then put into a choice.
This allows full flexibility for presenting options._

## `Explore Style`
The User Interface first checks which `room` the player character is in.
It fetches a list of descriptors and concatenates them in to one big description.

**(Proposal)** _It then displays a list of possible choices.
If the list of choices becomes too large, only essential choices should be listed, instead. Essential choices include directional choices. Below should be an instruction to "Inspect the room to interact with the objects here."_

**(Proposal)** _Alternatively, this should be handled by a commander parser, akin to Zork (An existing Text-Based Game)._

**Handling Descriptors** **(Proposal)**
_Both objects and rooms have descriptors. These descriptors must be put together in a way that best describes the room without being overly verbose.
As a solution to this issue, this style will count the length of its current description and increase the verbosity if it is able to.
If more objects are present than may be appropriate with regards to verbosity, the description should tell the user how many objects are left in the room and ask them to 'Inspect' the room for a full list._

_The `Explore Style` handles descriptors as below in chronological order:_
1. _Initialises a `description` that is is assigned a length limit._
2. _Retrieves the `Room Descriptor` at the player characters existing location._
3. _Counts the length of the `Room Descriptor`._
4. _If the length limit has not been reached, it will look to fill the remaining space:_
5. _First by adding a list of objects present in the `room`._
* _This is a simple list: In this room are the following objects: (`List of objects`)._
  * _If the list of objects exceeds the `length limit`, it will suggest "There are x more objects in the room. Press the `inspect room` option for a full list of objects.*_
6. _If the list of objects DOESNT exceed the length limit, objects get re-iterated through and their own descriptors are displayed instead._

_I will provide three examples to demonstrate the different outputs this will produce.
In the following examples these three descriptors exist:
**Room Descriptor:** You sit in a vast chamber of ice and rock.
**Feather Descriptor:** Laying on the floor is a gentle feather.
**Stalactite Descriptor:** Hanging sharp is an ice stalactite._


_**Full Description:** A description with only two objects might say a full description, such as:
"You sit in a vast chamber of ice and rock (Room Descriptor). Laying on the floor is a gentle feather (Object Descriptor of Feather). Hanging sharp is an ice stalactite. (Object description of a stalactite)."_

_**Minimal Description:** A description with many objects would instead read:
"You sit in a vast chamber of ice and rock (Room Descriptor). Also here are the following: Feather, Stalactite."_

_**Partial Description:** A description with some objects described and some instead listed would read:
"You sit in a vast chamber of ice and rock (Room Descriptor). Laying on the floor is a gentle feather (Object Descriptor of Feather). Also here the following: Stalactite."_

_Note: If the item list runs out of room, because there are too many items present, the game will instead ask the player to use the "Inspect" feature on the Room. This feature should display the full room description and a list of every single object, with pages for navigating the list. Much like the `Inventory Style`._

**Status Bar* **(Proposal)**
_This style contains a status bar which displays some information about the player character._

_Information might include:_
* _Current Location_
* _Current Time In-Game_
* _Character Name_
* _Health_
* _Status effects_ (Optional)

## `Interact Style` **(Proposal)**
_Should display the inspect descriptor of an object._
_Should also display all the interactions available for an object, such as dropping it, destroying it, moving it to a particular container, and all of its choices._

## `Inventory Style` **(Proposal)**
_The `Inventory Style` should be opened by a user from an option within the 'Explore Style'. Upon opening, it will display at the top a Status Bar similar or identical to that of the `Explore Style`. This Status Bar should include current weight carried and maximum weight carriable._

_This style will list a page of items of reasonable length. If the total number of items on a player exceeds this limit, page-change `option` should be made available. Current page and maximum page should also be displayed._

_Upon selecting an item, the `Interact Style` will be opened for that item._

## `Main Menu Style` **(Proposal)**
_Should display the following options upon launching the game:
* _Play as Guest - Plays as a temporary character that may later be associated with an account._
* _Log in as a Returning Player - Allows users to authenticate themselves and log in to an account. This lets them play with their player account and save their progress securely._
* _Options - Option the options submenu, which could list things such as text speed, instant text, colours, and using the text parser or choice lists._

_Should display the following options upon logging in:_
* _Continue (Last played character, [`Name`], [`Location`]) - Enters the game as the last-played character._
* _Select Character - Lists characters as options to play as, provides an option to create a new character, or delete a character._
* _Log out of this Account - Logs out of the account._
* _Options - As described above_