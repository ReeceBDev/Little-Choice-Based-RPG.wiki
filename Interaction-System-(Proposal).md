## Purpose of this Document
I'm quickly putting notes here about considerations I've made in regards to the interaction system.

I updated the interaction system fully but the exact ins and outs of handling interactions on GameObjects require further considerations.
For example:
* Encapsulating common functions
* Handling Concurrency
* Dynamically adding and removing possible interactions

I'm also throwing in the deserialisation of JSONs here since it relates to GameObjects, and in particular how all of the interaction information gets properly populated.

## ENCAPSUALTING COMMON FUNCTIONS
-----------------------------------
ENCAPSUALTING COMMON FUNCTIONS
(And putting them into independent systems)
-----------------------------------

choice 1.
choice 2.
choice 3.

Break functionality and repair functionality is encapsulated in systems.

choice 1 selected.
says "break()"
=> breakSystem.break()
=> additional local break functionality()

choice 2 selected
says "repair(using target)"
=> repairSystem.repair(target)
=> additionalLocalRepairFunctionality()

choice 3 selected
says "electrify()"
=> electrifySystem.eventElectrify();
}

This system may be put on any number of gameobject.
The gameobject is stored in each system instantitaion upon initialisation.


The initialisation of each system could check if its parent object implements the correct interface.
This can be done easily: https://stackoverflow.com/a/410230
That way the systems can be responsible for adding choices to the parent object automatically.
But how? Because break() and repair() are on the parent class not on the system...
This way each system is responsible for its own implementation.

YES I CANM, JUST GIVE IT THE BASE OBJECT ITSELF AND THEN IT CAN IMPLEMENT CHOICES INTO A LIST ON THE OBJECT :D

## Property Change Observers
------------------------------------------
PROPERTY CHANGE OBSERVERS
(originally for automatically adding and removing choices)
------------------------------------------

what if each system holds its own event handler which is observing the source object?
In order to decouple breaksystem and repairsystem…

Since
Break() sets the property IsBroken to 0...
That means Repair has to watch property IsBroken.
Upon becoming 1, repair will add in a new choice. 

PERFECT!

(So there needs to be a subscription system to multiple properties)
Consider the two options:
1. A list on each object of properties that get watched and their observers.
i.e. 
- BreakSystem, IsBroken
- RepairSystem, IsBroken
- RepairSystem, AnotherProperty
- BreakSystem, AnotherProperty
And then its just on the object of
When a property Gets Updated, check the list for it and update every observer that relates to it.

2. Alternatively, whenever the properties list is updated, all observers could be made aware. These observers then do their own checks. (This probably means GetProperty needs to be instantaneous and not iterate through a list!)
i.e.
- Normal event mechanics

Answers the question:
-----------------------------------------
When do objects generate their choices?

Consider a multiplayer game:

- The choices should change as soon as they are able, not just when they need to be called, right?
Since they *always* need to be called and kept up-to-date.
-----------------------------------------

Therefore, a new proposal:
Event system to keep the choices on that object up to date.
Players just fetch the existing list of choices.

## HANDLING CONCURRENCY
-------------------------------------------------
HANDLING CONCURRENCY
(during GameObject modification)
-------------------------------------------------

EASY: Lock first, then interact, then update its choices, then unlock.
During the locked period, if access is attempted, return the error message to the player "Scheduling your action. That item is already in use by another player."
"The action will try again once their action has had time to complete."

They should have the option to cancel this at any time :)
Like "Press Esc. To cancel your action."

-- Avoiding Deadlocks --
Everything that will be used should be locked (minimally). If something is currently locked, the whole thing should be scheduled to try again after the lock becomes unlocked. But it shouldnt keep things under lock until it actually attempts to execute.
Upon attempting to execute, thats when it should lock, check that what it wants to do is still possible (checking choices, properties it will use, etc.), and then execute, update those objects, then unlock.

-- Handling Actions that Become No Longer Possible --
If something cannot be done, thats when it throws the error message to the user that an action couldnt complete because the target has been changed by another interaction already.

-- InteractionController, GetChoices() --
This must also be updated so that it knows to either wait for the objects to be unlocked, or return the unlocked objects first and scheduling the locked objects to be sent once they complete.
(The latter requires the UI to be able to update with additional information)

New Question: This covers objects, but what about rooms...?

Answers original question:
---------------------------------------

There should be logic upon executing a choice where it checks that that object is still workable, and freezes it, claiming the choice, does work on it, and then... Or should it? Hmm...

If the user sends the request to make a change,
That shouldn't get considered until all parameter data is fulfilled *anyway*
So the choicehandler will process it and then send it across...

Boom, now its a race condition.
But the methods on objects will never be interrupted, anyway.

But what if two people break an object at the same time, i'd guess whichever fired last would be accepted.
So does there have to be some sort of system to ensure that the option is still available once it lands, and if it is, then execute it? 
IT still presents a race condition. --- Because what if two players land a choice at exactly the same time and the choices are therefore both present upon landing?
Maybe look into dealing with race conditions.
------------------------------------------

## DESERIALISING JSONS
----------------------------------------------------
DESERIALISING JSONS
----------------------------------------------------

When reading jsons and populating the classes, it must go in this order:

1. Initialise the class.
The creator will then look at the properties that it needs and ask:
What descriptors do you want, yada yada, and assume "Yes" for everything else, like breakability and so on.
It should also populate the creator with existing properties that may have already been set.

2. Upsert the properties

3. This should automatically trigger interaction population using the new property change observer events.