### Purpose
Proposal for the Persistent-State functionality. Outline high-level technical details and suggest an implementation. Will additionally look at how the persistent state will be backed-up and updated, since changes to the main code may otherwise clash with the persistent-state database.

## Feature Outline


## Requirements
* Persistence of the World-State during Run-Time
* Loading the persistent world-state upon starting the server.
* New objects should be loaded 
* Locking per object to remain compliant with [ACID Principles](https://en.wikipedia.org/wiki/ACID)
  * This should be set on the (Data Mapper/Table Gateway/The in-game object listing itself), **not a key on the Database**, in-case of a server-crash.



## Additional Feature (Optional)
* De-constrain the size of the world from RAM.
Reason: RAM is limited. Automatic world generation will feature in parts of the game-world. (Low prority - I've enough ram for now by far.)
Solution: Loading the persistent world-state during run-time. 
This requires:
  * High performance
  * Regions around the players to load.
    * Adaptability to the regions, for example, a player running in a straight line over and over should have that frontal area rendered first for maintaining performance as much as possible.
  * Potential issue: Players might not see database updates when entering a Room that had on-goings which they were not present for.
    * Reason: The database might not be updated in time.
    * Preferred Solution: Players and systems interact only with live objects, not with database data.
  * Potential issue: If database data will be accessed directly by in-game systems or players, the above still might occur.
     * Solution: Requires Feedback to the Server for what updates need to be made. A list gets made of changes that will be sent to the database. These updates get sent to all parties or systems viewing the content. Only when the database confirms that the changes have been made, list be dropped.
        * Potential Issue: This might still require each party to view that confirmation individually, per item. Otherwise the list might be dropped and the changes might not have propogated.
        * Solution: Each change needs to be timestamped and logged, and a pending-change must be confirmed by each party that requires it.
        * Issue: How do you know which parties require it, if it's listen-only. 
        * Solution: A log should be kept for each change and the state of each client should be compared with the database.
      * **Note: I have noticed this is becoming obscenely complex and thus costly with regards to performance. I might avoid any instance where the data-base is trying to source information, instead only electing to perform reads and modifications to objects-in-memory, never reading directly from the database.**
