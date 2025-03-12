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
### **Logical timing**

I expect I will be running into hitches with logic timing.

**Potential solutions**
1. A logic sequencer of some kind. ``To process received commands in an ordered manner, remove duplicate commands or test the command is sensible, first.``
2. Client-sided logic. ``This will help move some logic outside of the main program, which will enable the user experience to be snappier especially within menus.``
3. Multi-threaded logic. ``Since everything happening linearly may still retain some issues, separating this might help things perform without hitches.``