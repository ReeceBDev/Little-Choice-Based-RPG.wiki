### Purpose
Proposal for what functionality User Interface provides and how it could be laid out. Outlines high-level technical details and suggest an implementation. For example, this might look at what is needed and why. Any and all thoughts on this topic should go into this.

## Implementation Outline
The User Interface should output information relevant to the player's character location, condition and status. It should also receive information about what options and `Choice`'s the user can perform and list them for the user. The user may then select an option for execution by the User Interface.

The User Interface should display in different ways depending on its use case. This may be implemented using the Strategy Pattern. Each strategy should be referred to as a User interface `Style`.

User Interface Styles:
* `Explore` - Should describe the existing room and its contents. Will provide a list of available 'Choice'. Will let the user choose one and execute that 'Choice.'
* `Interact`  - Should give players a list of `Choice`'s to do with an particular in-game object if there is no obvious default action.
* `Inventory` - Should display the players' current inventory, weight and weight limit. Should be able to span multiple pages. Allows players to select an item that they carry and interact with it further using the `Interaction Style`.
* `Main Menu` - Should display upon launching the game. Shows the current player account. Lets users continue as their last-played character or create a new character. If not logged in, lets players log in or play as a guest. The log in option should transition to the Authentication screen.

**Handling Options and `Choice`** **(Proposal)**

Each style will generate its own list of options. These options may be created for each Choice.
The options are internal to the User Interface, while each `Choice` is found from the existing in-game environment and then put into a choice.
This allows full flexibility for presenting options.

## `Explore Style`
The User Interface first checks which `room` the player character is in.
It should fetch all `descriptor` of the room and its contents and concatenate them into one big description.

It then displays a list of possible `choice`.
If the list of `choice` becomes too large, only essential `choice` should be listed, instead, such as directional `choice`. Below should be an instruction to "Inspect the room to interact with the objects here."

Alternatively, this should be handled by a commander parser, akin to Zork (An existing Text-Based Game).

**Handling Descriptors**
Both objects and rooms have a list of `descriptor`. These descriptors must be put together in a way that best describes the room without being overly verbose.
As a solution to this issue, this style will count the length of its current description and increase the verbosity if it is able to.
If more objects are present than may be appropriate with regards to verbosity, the description should tell the user how many objects are left in the room and ask them to 'Inspect' the room for a full list.

The `Explore Style` handles descriptors as below in chronological order:
1. Initialises a `description` that is is assigned a length limit.
2. Retrieves the `Room Descriptor` at the player characters existing location.
3. Counts the length of the `Room Descriptor`.
4. If the length limit has not been reached, it will look to fill the remaining space:
5. First by adding a list of objects present in the `room`.
* This is a simple list: In this room are the following objects: (`List of objects`).
  * If the list of objects exceeds the `length limit`, it will suggest "There are x more objects in the room. Press the `inspect room` option for a full list of objects.*
6. If the list of objects DOESNT exceed the `length limit`, objects get re-iterated through and their own descriptors are displayed instead.
7. Once again, this detailed re-iterating stops at the point where the `length limit` would become exceeded.

**Description Examples**
I will provide three examples to demonstrate the different outputs this will produce.
In the following examples these three descriptors exist:
1. **Room Descriptor:** You sit in a vast chamber of ice and rock.
2. **Feather Descriptor:** Laying on the floor is a gentle feather.
3. **Stalactite Descriptor:** Hanging sharp is an ice stalactite.


* **Full Description:** A description with only two objects might say a full description, such as:
  * "You sit in a vast chamber of ice and rock (Room Descriptor). Laying on the floor is a gentle feather (Object Descriptor of Feather). Hanging sharp is an ice stalactite. (Object description of a stalactite)."

* **Minimal Description:** A description with many objects would instead read:
  * "You sit in a vast chamber of ice and rock (Room Descriptor). Also here are the following: Feather, Stalactite."

* **Partial Description:** A description with some objects described and some instead listed would read:
  * "You sit in a vast chamber of ice and rock (Room Descriptor). Laying on the floor is a gentle feather (Object Descriptor of Feather). Also here the following: Stalactite."

Note: If the item list runs out of room, because there are too many items present, the game will instead ask the player to use the "Inspect" feature on the Room. This feature should display the full room description and a list of every single object, with pages for navigating the list. Much like the `Inventory Style`.

**Status Bar**

This style contains a status bar which displays some information about the player character.

Information might include:
* Current Location
* Current Time In-Game
* Character Name
* Health
* Status effects (Optional)

## `Interact Style`
Should display the inspect descriptor of an object.
Should also display all the interactions available for an object, such as dropping it, destroying it, moving it to a particular container, and all of its choices.

## `Inventory Style`
The `Inventory Style` should be opened by a user from an option within the 'Explore Style'. Upon opening, it will display at the top a Status Bar similar or identical to that of the `Explore Style`. This Status Bar should include current weight carried and maximum weight carriable.

This style will list a page of items of reasonable length. If the total number of items on a player exceeds this limit, page-change `option` should be made available. Current page and maximum page should also be displayed.

Upon selecting an item, the `Interact Style` will be opened for that item.

## `Main Menu Style`
Should display the following options upon launching the game:
* Play as Guest - Plays as a temporary character that may later be associated with an account.
* Log in as a Returning Player - Allows users to authenticate themselves and log in to an account. This lets them play with their player account and save their progress securely.
* Options - Option the options submenu, which could list things such as text speed, instant text, colours, and using the text parser or choice lists.

Should display the following options upon logging in:
* Continue (Last played character, [`Name`], [`Location`]) - Enters the game as the last-played character.
* Select Character - Lists characters as options to play as, provides an option to create a new character, or delete a character.
* Log out of this Account - Logs out of the account.
* Options - As described above