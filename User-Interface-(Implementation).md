### Purpose
Outlines what functionality User Interface provides and how it is laid out. Considers variations in the User Interface's design, including stylistic effects. Will talk about how the User Interface engages with the rest of the code-base. Functionally using the user interface should also be discussed enough to attain at least a minimum viable use-case.

> This implementation is incomplete. Some content will be marked as **(Proposal)** and outline planned functionality.

## Implementation Outline
The User Interface outputs information relevant to the player's character location, condition and status. It also receives information about what options and `Choice`'s the user can perform and lists them for the user. The user can then select an option for execution by the User Interface.

The User Interface can display in different ways depending on its use case. This is implemented using the Strategy Pattern. Each strategy is referred to as a User interface `Style`.

User Interface Styles:
* `Explore` - Describes the existing room and its contents. Provides a list of available 'Choice''s. Let's the user choose one. Executes that 'Choice.'
* `Interaction` **(Proposal)** - _Should give players a list of `Choice`'s to do with an particular in-game object if there is no obvious default action._
* `Inventory` **(Proposal)** - _Should display the players' current inventory, weight and weight limit. Should be able to span multiple pages. Allows players to select an item that they carry and interact with it further using the `Interaction Style`._
* `Main Menu` **(Proposal)** - _Should display upon launching the game. Shows the current player account. Lets users continue as their last-played character or create a new character. If not logged in, lets players log in or play as a guest. The log in option should transition to the Authentication screen._
* `Authentication` **(Proposal)** - _Should allow users to authenticate themselves and log in to an account. This lets them play with their player account and save their progress securely._

Information displayed by the User Interface, sorted by `Style`:
