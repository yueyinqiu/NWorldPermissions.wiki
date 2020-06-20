Here is the introduction of the 'offline-players-tracker' in 'config.yml' and the command '/wp tp offline'.

You should simply learn how it works or you may face some problems.

When 'offline-players-tracker.enabled' is 'true', every time a player exit the game, the position will be recorded.
When 'offline-players-tracker.record-only' is 'false' (and 'offline-players-tracker.enabled' is still 'true'), the player joining the game will be teleported here.

So when issuing '/wp tp offline' the record will be changed, and when they join the game, they will be teleported.
So, this command requires 'offline-players-tracker.enabled' is true and 'offline-players-tracker.record-only' is false.

And when you want to teleport all the players out a world, you may issue commands like that way to make sure all players are teleported:
- /wp tp offline <world> <mark>
- /wp tp online <world> <mark>
- /wp tp offline <world> <mark>