# Foosball Bot Wiki

Welcome to the wiki for the glorious slack-based foosball management bot!

## General Help

Type `!help` in the #foosball channel (or in a private message to the Foosball Bot) for general help. The bot will do a better job explaining the various commands than any wiki.

## Tips and Tricks

The `!leave` command works even after teams have been formed, although your former teammate(s) may take offense.

The `!join` command *also* works after teams have been formed, although your new teammate(s) may give offense.

Some of the achievements don't work! There's an achevievement for working out which ones, but it's sadly one of the ones that don't work.

## Matchmaking

Matchmaking uses the [Trueskill python package](https://trueskill.org/), based on the [Trueskill system](https://en.wikipedia.org/wiki/TrueSkill) used by Microsoft in less important online game experiences. It is thus foolproof and perfect as long as you don't try to understand or question it, ever.

When pitting teams against each other, the matchmaking system tries to optimize the "quality" of the matches, which is to say its estimate of how evenly skilled the two teams are. Disparity between players on each team makes this hard and unreliable, but it does its best.

## Suggestions, Comments

If you have ideas for improvements, please request access to the github project and code them yourself!

Alternatively, you can submit your wildest pipe dreams anonymously in [this shared document](https://docs.google.com/document/d/1s25pArlsl3bYPdHuP9umvJdYqvUHEdmO2Eyn4X6Sip0/edit?usp=sharing)

All suggestions are welcome. Some may even be implemented.