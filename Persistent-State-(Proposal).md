### Purpose
Proposal for the Persistent-State functionality. Outline high-level technical details and suggest an implementation. Will additionally look at how the persistent state will be backed-up and updated, since changes to the main code may otherwise clash with the persistent-state database.

## Feature Outline
The state of the world should have permanence. This means that the objects and rooms within the environment need to have their properties and status saved to disk. All changes to the world-state should be replicated very often, preferably after every single change. This data must be loaded again when the game starts. Updates to the game code must be reflected in the permanence data to remain compliant. Permanence data should be generated on game-start. Updates to the game should update data in the database, but only as minimal as necessary, in order to best preserve world-state.

**For example,** changing the properties on an object's code should add and remove the database properties for that permanence data. But removing that type of object entirely from the game should remove that permanence data entirely. Similarly, changing which objects are within a room should regenerate those rooms, but retain items that are in players' possessions.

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
Interacting with the database should be done using [EF Core](https://learn.microsoft.com/en-us/ef/efcore-and-ef6/#ef-core). (Outline the purpose behind using EF Core)

> I greatly value automation. I want to automate schema updates and data changes, instead of generating-then-deploying database migration code _manually_. ~ Reece

**Note:** Ordinarily, databases reflect relationships independent of object-oriented programming. The purpose of the database is solely to provide permanence for largely unique datasets where the only commonalities are types and inheritance. I will proceed to model the database around the objects, not the data within them. (Proceeding like this prevents additional complexity being added needlessly to try to fulfil the idea of what a database "Should" be. This is commonly seen in real-world practice.)

## Database Structure
The database should be structured around the [Concrete Table Inheritance Pattern](https://martinfowler.com/eaaCatalog/concreteTableInheritance.html), which maps one unique table to each unique object-type.

**All entries must contain:**
* A Unique ID, which does not change every time the object is instantiated.
  * This ID must somehow associate with the original object seed. Otherwise, changes to the seed will not effect the object...... (More Below in Potential Issues)
* Type, for instantiating the objects in-memory.

There must be a Room Table, also...

**Note:** Since objects are instantiated and then stored in-memory, it will be quicker to query the in-memory objects directly, rather than trying to query the database for additional relations. Therefore, no parent information or inheritance information is required.
Wait, isn't it better to use NoSQL then...

## Potential Issues:
** Issue: ** Changes to an objects' original seed will not effect the object in the database.
** Reason: ** Objects will not be associable with their unique implementations after being initially seeded. A database entry's UniqueID cannot be easily associated with the original object seed. Therefore, changes will not replicate upon being updated.
** Solution: ** Changes to a `Room` should always regenerate that room from scratch. Only changes to

Customised Room Seeding JSONs -> Populate Room Schemas (Code) -> Require unique objects, which get populated by Customised Object Seeding JSONs -> Objects Schemas (Code)

Regenerating Rooms should be done by a re-runnable command. It should also be able to regenerate only each variant if it wants to. Regenerated rooms should also refresh the RoomDirections of the re-generated rooms.

Regenerating Unique Rooms should be done every time a change is made to their Customised Room seeding JSONs.

Regenerating objects should be done every time a change is made to their customised object JSONs. Player-owned objects should be re-generated, but kept on the player.
Rooms will contain lists of object JSONs that it should contain. Those object JSONs will contain all the unique objects in that room.

**Note:** The JSONs are used to customise the code schemas. Therefore, changes to the code don't matter, since the code itself will never declare state about a room or object. If the code changes something that a JSON must declare or previously declared, then updates to the JSONs will have to occur anyway. Subsequently, the database will be updated to reflect the JSONs. But wait, doesnt the database schema reflect the CODE SCHEMAS? Oh my god.

## The Concrete Table Inheritance Pattern

In the [Concrete Table Inheritance Pattern](https://martinfowler.com/eaaCatalog/concreteTableInheritance.html) pattern, each table only contains its own instantiations (instead of requiring cross-referencing which spreads child information across parent classes.) This allows all the data easily navigable and readable. All relevant data is immediately visible even when looking directly at the database itself.

**Denormalised Schema** The data schemes are denormalised in the [Concrete Table Inheritance Pattern](https://martinfowler.com/eaaCatalog/concreteTableInheritance.html). 
This means that each table will contain all the data relevant to a type. For example, a "Tree" table will contain all the information contained in its parent class "Plant".
 
**Concrete Classes Only** Only concrete classes have tables in the [Concrete Table Inheritance Pattern](https://martinfowler.com/eaaCatalog/concreteTableInheritance.html). For example, if the "plant" is abstract, there is no need for a "plant" table.

**Note:** Modifications to the dataset should only occur by changing the associated `JSON` or -- wait, am I changing the JSON or the code itself? Which one will update the schema and when?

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

* **Issue:** No easy way to modify several objects across rooms, when the rooms are unknown.

* **Reason:** If objects are not loaded in-memory, they will not be able to listen to events.

* **Solution:** Inheritance hierarchies will need their own table. Similarly, all entries will need a reference to their parent type. Similarly, groups of objects may also need their own table. 