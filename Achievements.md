# Functionality Contemplation
Achievements could be direct, like reacting to number of wins, loses etc., or meta, where the number of command invocations and similar is accounted for. One way to put these things into a system is by way of "behaviors," like "win", "lose", "invoke command", "join game", "leave game" etc. The call sites just have to tell the achievements system about the observed behaviors and it will handle updating achievement instances with the new state data for the given user(s).

Each achievement class instance should inherit from and implement a base `Achievement` class. It's important that each instance can state which behaviors it accepts, an update function to process behaviors as they happen (channeled via an overall achievements manager class - `Achievements`?), and a way to serialize/deserialize progress data per user so it can be persisted in the achievements JSON data store.

The overall achievements manager should load/save data about which users have certain achievements and their progress by serializing from each of the instances.

# Ideas for achievement behaviors
* Winning a match
* Losing a match
* Invoking a command (meta)
* Joining today's game
* Leaving today's game

# Ideas for achievements
* Stats Obsessive: Checked `!mystats` 100 times
* Commander: Invoked 10 commands
* Commander Lieutenant: Invoked 20 commands
* Commander Captain: Invoked 30 commands
* Commander Major: Invoked 40 commands
* Commander Major General: Invoked 50 commands
* Commander Lieutenant General: Invoked 75 commands
* Commander General: Invoked 150 commands
* Commander Field Marshal: Invoked 300 commands