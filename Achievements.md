# Functionality Contemplation
Achievements could be direct, like reacting to number of wins, loses etc., or meta, where the number of command invocations and similar is accounted for. One way to put these things into a system is by way of "behaviors," like "win", "lose", "invoke command", "join game", "leave game" etc. The call sites just have to tell the achievements system about the observed behaviors and it will handle updating achievement instances with the new state data for the given user(s).

Each achievement class instance should inherit from and implement a base `Achievement` class. It's important that each instance can state which behaviors it accepts, an update function to process behaviors as they happen (channeled via an overall achievements manager class - `Achievements`?), and a way to serialize/deserialize progress data per user so it can be persisted in the achievements JSON data store.

The overall achievements manager should load/save data about which users have certain achievements and their progress by serializing from each of the instances.

## Meta-achievements
Importantly, getting achievements should be able to trigger other achievements. And achievements need to be able to view data saved for other achievements. So achievement data should probably be stored centrally (per user).

# Ideas for achievement behaviors
* Winning a match
* Losing a match
* Invoking a command (meta)
* Joining today's game
* Leaving today's game

# Ideas for achievements
* Stats Obsessive: Checked `!mystats` 100 times
* Commander: Invoked 10 commands 👍 
* Commander Lieutenant: Invoked 20 commands 👍
* Commander Captain: Invoked 30 commands 👍
* Commander Major: Invoked 40 commands 👍
* Commander Major General: Invoked 50 commands 👍
* Commander Lieutenant General: Invoked 75 commands 👍
* Commander General: Invoked 150 commands 👍
* Commander Field Marshal: Invoked 300 commands 👍
* Bronze participation trophy: Join 5 games.
* Silver participation trophy: Join 50 games.
* Gold participation trophy: Join 100 games.
* Bronze Winner: Won a match.
* Silver Winner: Won 5 matches!
* Gold Winner: Won 50 matches!! Now get back to work.
* Bad Luck: Lost a match.
* Extremely Bad Luck: Lost 5 matches.
* Unbelievably Bad Luck: Lost 10 matches.
* Black Voodoo: Lost two matches in a row.
* Extremely Black Voodoo: Lost three matches in a row.

* No Cigar: Lose a game at Golden Goal.

* Three Musketeers: Win a game on a three-player team.
* Three Stooges: Lose a game on a three-player team.
* Strength in Numbers: In a three-player team, beat a two player team.
* Mini-tournament: In a three-player team, beat two other three-player teams on the same day.

* Josef Bican: Make the top 5 list (by score)
* Tired of Winning: Make the top 5 list (by wins)
* Bayern-München: Make the top 5 teams list
* Team player: Make the top 5 teams list in multiple teams.

* Obsessed: Checked stats 10 times.
* Self-obsessed: Checked own stats 10 times.

* Reporter: Reported a score with !win, !lose or !score.
* Journalist: Reported 10 scores with !win, !lose or !score.
* Fake News: Tried to report an already scored or non-existent match.

* Gracious loser: Reported a game in which your team lost.
* Shameful loser: Try to report a loss to foosball bot in a DM.

* RTFM: Use the !help command. 👍

* Flawless Victory: Win a perfect match.
* Flawless Defeat: Lose a perfect match.

* Scorigami: Achieve a previously unachieved score.

## Meta:

* Achiever: Got an achievement.
* Overachiever: Got 5 achievements.
* Extreme Overachiever: Got 10 achievements.
* Grand Supreme Overachiever: Got all currently known achievements.
