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
* Commander: Invoked 10 commands 👍 
* Commander Lieutenant: Invoked 20 commands 👍
* Commander Captain: Invoked 30 commands 👍
* Commander Major: Invoked 40 commands 👍
* Commander Major General: Invoked 50 commands 👍
* Commander Lieutenant General: Invoked 75 commands 👍
* Commander General: Invoked 150 commands 👍
* Commander Field Marshal: Invoked 300 commands 👍
* Bronze participation trophy: Join 5 games 👍
* Silver participation trophy: Join 50 games 👍
* Gold participation trophy: Join 100 games 👍
* Early Bird: Be the first player to join the game of the day 👍
* Bronze Winner: Won a match 👍
* Silver Winner: Won 5 matches! 👍
* Gold Winner: Won 50 matches!! Now get back to work. 👍
* Bad Luck: Lost a match 👍
* Extremely Bad Luck: Lost 5 matches 👍
* Unbelievably Bad Luck: Lost 10 matches 👍
* Black Voodoo: Lost two matches in a row
* Extremely Black Voodoo: Lost three matches in a row

* No Sweat: Win a match at Golden Goal 👍
* No Cigar: Lose a match at Golden Goal 👍

* Three Amigos: Win a match on a three-player team 👍
* Three Musketeers: Win 3 matches on a three-player team 👍
* Three Kings: Win 33 matches on a three-player team 👍
* Holy Trinity: Win 333 matches on a three-player team 👍

* Three Stooges: Lose a match on a three-player team

* Strength in Numbers: In a three-player team, beat a two player team 👍
* E Pluribus: In a three-player team, beat a two player team 10 times 👍
* My Name is Legion: In a three-player team, beat a two player team 50 times 👍

* Mini-Tournament: In a three-player team, beat two other three-player teams on the same day

* Josef Bican: Make the top 5 list (by score)
* Tired of Winning: Make the top 5 list (by wins)
* Bayern-München: Make the top 5 teams list
* Team Player: Make the top 5 teams list in multiple teams

* Obsessed: Checked stats 10 times with `!stats` 👍
* Self-Obsessed: Checked own stats 10 times with `!mystats` 👍

* Reporter: Reported a score 👍
* Journalist: Reported 10 scores 👍
* Anchorman: Reported 50 scores 👍
* Special Correspondent: Beat five other people to reporting a score (after a 3v3 match)
* Gracious Loser: Reported a match in which your team lost
* Snitch: Report a match you weren't in 👍
* Fake News: Tried to report an already scored or non-existent match

* RTFM: Use the !help command. 👍
* Butterfingers: Provide invalid parameters for a command
* I Before E: Misspelled "achievements" 👍

* Flawless Victory: Win a perfect match 👍
* Flawless Defeat: Lose a perfect match 👍

* Scorigami: Achieve a previously unachieved score

* Sore: Leave the #foosball channel 👍 
* Detoxing: Leave the #foosball channel 5 times 👍 
* I Wish I Could Quit You: Leave the #foosball channel 10 times 👍 

## Meta:

* Achiever: Got an achievement
* Overachiever: Got 10 achievements
* Extreme Overachiever: Got 25 achievements
* Grand Supreme Overachiever: Got all other currently known achievements
