### Purpose
Proposal for the Persistent-State functionality. Outline high-level technical details and suggest an implementation. Will additionally look at how the persistent state will be backed-up and updated, since changes to the main code may otherwise clash with the persistent-state database.
Updating the database should be done using [EF Core](https://learn.microsoft.com/en-us/ef/efcore-and-ef6/#ef-core). (Outline the purpose behind using EF Core)

## Feature Outline
The state of the world should have permanence. This means that the objects and rooms within the environment need to be saved to disk. All changes to the world-state should be replicated very often, preferably after every single change. This data must be loaded again when the game starts. Updates to the game code must be reflected in the permanence data to remain compliant. Permanence data should be generated on game-start. But when data needs to be changed, it must only be changed minimally. 

**For example,** changing the fields on an object should just add and remove the fields for that permanence data. But removing that type of object entirely from the game should remove that permanence data entirely. Similarly, changing which objects are within a room should regenerate those rooms, but retain items that are in players' possessions.

## Requirements
* Persistence of the World-State during Run-Time.
* Loading the persistent world-state upon starting the server.
* Updates to the server should update the database schemas.
  * Additionally, New object/room schemas should be loaded in. Old object/room schemas should be removed.
* Locking per object to remain compliant with [ACID Principles](https://en.wikipedia.org/wiki/ACID)
  * This should be set on the (Data Mapper/Table Gateway/Done using in-game object listing itself), **not a key on the Database**, in-case of a server-crash.
* When no database is attached, the program should still continue in-memory, but throw a permanently-visible warning.
* Players should only be allowed to connect when persistence is loaded and up-to-date.
  * An error should throw when trying to connect before this.
* Any changes to rooms players are within should be checked to see if they become trapped. If there is no unconditionally accessible RoomDirection, players should be moved to their re-spawn point or previously visited town. _Players should be informed of this next time they log-in._

## Implementation
A [PostgreSQL](https://www.postgresql.org/) database should be deployed to contain the data for objects. Upon loading the game, the database should be populated with new and updated information. Updated information should intelligently over-write old information.

> I greatly value automation. I want to automate schema updates and data changes, instead of generating-then-deploying database migration code _manually_. ~ Reece

**Note:** Ordinarily, databases reflect relationships independent of object-oriented programming. I will proceed to model the database around the objects, not the data within them. The purpose of the database is solely to provide permanence for largely unique datasets where the only commonalities are types and inheritance. (Proceeding like this prevents additional complexity being added needlessly to try to fulfil the idea of what a database "Should" be. This is okay as it is commonly seen in real-world practice.)

## Database Structure (Incomplete)
The database should be structured around the [Concrete Class Table Pattern](https://martinfowler.com/eaaCatalog/concreteTableInheritance.html), which maps one unique table to each unique object-type.

Data will be denormalised. Therefore, each table will contain information relevant to the object. (Do I want to denormalise the data? Whats the purpose if im only changing things outside the database...)
**Note:** Modifications to the dataset should only occur by changing the associated `JSON` or -- wait, am I changing the JSON or the code itself? Which one will update the schema and when?

Recursive CTE
Concrete class tables (?)
Denormalisation (For visualising data in a database for ease of modification.)
WAIT. Modifying a child-class wont modify the parent class and visa versa... unless automated... Since this is an edge-case, maybe i shouldnt worry abot it anyway. Maybe commands in the console will suffice, too.

## Potential Issues
**Issue:** Re-joining players will be read from the database. Leaving players will have their changes replicated to the database.
Changes that happen to them when they are offline might not replicate to the database before they re-join.

**Solution:** Players should be allocated an `IsOnline` boolean value stored on their database entry.
Upon disconnecting, their status `IsOnline` status will be set to `false`. Like all changes, this change will already be implicitly pending as a database update.
Re-joining players will only be allowed to re-join when considered "Offline". This will confirm that the re-joining players are given up-to-date data.

**Note 1:** To avoid a misinformation bug when the server crashes, players should be set back to "Offline" upon server-start, before allowing players to connect.

**Note 2:** Players re-joining while set as "online" should throw an error. The error should inform the user that they are considered already "Online" and to try again, or contact their database administrator if it persists. It could also let them know that restarting the server will fix this issue.

## Additional Features (Optional)
**Feature:** De-constrain the size of the world from RAM. _(Low priority - I've enough ram for now by far.)_
* **Reason:** RAM is limited. Automatic world generation will feature in parts of the game-world.
* **Method:** Load the persistent world-state during run-time. 

**Requirements:**
  * High database performance.
  * Regions around the players to load.
    * Adaptability to the regions, for example, a player running in a straight line over and over should have that frontal area rendered first for maintaining performance as much as possible.


**Potential issues:**

* **Issue:** Players might not see database updates when entering a Room that had on-goings which they were not present for.

* **Reason:** The database might not be updated in time.

* **Solution:** Players and systems interact only with live objects, not with database data.

**Note: Only read and modify objects in-memory. Do not read directly from the database. In-memory objects are a single source of truth. Reading from the database at the same time means both the in-memory objects and the database-objects act as a source of truth. Running the server from the database at the same time as having those objects in-memory will cause a contingency conflict. It is okay to make reads on the database when no objects are loaded in memory.**