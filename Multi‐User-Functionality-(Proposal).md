### Purpose
Proposal for the multi-user functionality and what that may look like.
Outline high-level technical details and suggest an implementation.
For example, this might look at what is needed and why. Any and all thoughts on this topic should go into this.

## Feature Outline
Enables multiple users to interact with the application simultaneously.
Each user should be given their own player character. This player character should be authenticated.
Each character should, independently of one another, interact with the world and receive information to a unique user interface.

> I anticipate that this will be the most difficult feature to implement, and will probably require massive restructuring of the existing code-base to facilitate. But I will strive my best towards this, even if it means re-writing everything over and over again. ~ Reece

## Requirements
* **Authentication** - Users need authenticating to be matched to their correct player profiles. I'd like this to be done externally, to avoid storing sensitive data.
* **Unique player characters** - Each user needs an individual player profile, character, gear and so on. These should be able to simultaneously interact with the world, at an individual pace.
* **Unique user interfaces** - Each user needs their own user interface independent from one another, to send commands and receive information.

## Expected issues:
### Logical timing

When a player sends a command that takes a long time to execute, everything else will hang. Other users will not be able to open menus, or even start the game, until it is complete. Therefore, the logical workload needs to be distributed so that it can work simultaneously, enabling multiple users to use the system at once.

**Potential solutions**
1. Client-sided logic. ``This will help move player-specific logic outside of the main program, which will enable the user experience to be snappier especially within menus.``
2. A logic sequencer of some kind. ``To process received commands in an ordered manner, remove duplicate commands or test the command is sensible, first.``
3. Multi-threaded logic. ``Since everything happening linearly may still retain some issues, separating this might help things perform without hitches.``

### Discussion
**Client Sided Logic**

I've realised that since each player will ideally need independent logic, all of it should be done on the client-side. This way, player-specific processing is outsourced to run separately. The player client can simply interface with the server, which may process requests whenever it wants, since it no longer needs to be immediate.

This could even be further scaled later up or down as needed. Some examples of that:
* Moving logic to the server may increase security and compliance and decrease the risk of errors.
* Move logic to the client may increase performance dramatically, since there will be no hanging to perform the task.

If I do need to consider moving player-specific logic to the server-side, I should consider how that gets handled to remain performant. For example, multi-threading, or even as a separate process (or separate processes per player?). This will need further consideration.

**Multi-Threaded Logic**

Could be as simple as one thread being responsible for simulating the world, like NPC decisions, damage, world generation and so on.

While a separate thread is responsible for running each object action or interaction, queued from the scheduler.
(This should let me watch for performance issues and hangs, while keeping things linear.)

Any additional player-centric workload that happens server-side might best be handled by an additional thread.

**Scheduler**

I like the idea of this a lot, for monitoring performance and ensuring tasks don't get executed when they no longer can be.
This can integrate well with metrics and logging.