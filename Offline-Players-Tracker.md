Here is the introduction of the 'offline-players-tracker' in 'config.yml' and the command '/wp tp offline'.

You should simply learn how it works or you may face some problems.

When 'offline-players-tracker.enabled' is 'true', every time a player exit the game, the position will be recorded, and the player joining the game will be teleported here (they will be teleported 'offline-players-tracker.teleport-times.position-unchanged' times).

After issuing '/wp tp offline' the record will be changed, and when the players join the game, they will be teleported (they will be teleported 'offline-players-tracker.teleport-times.position-changed' times).

You can set the times to zero('0') if you don't want them to get teleported.

Setting 'teleport-times' bigger to one('1') or more could also avoid the commands like '/back', which teleport you to the previous position. If you're using 'Essentials' and want this feature, set 'register-back-in-listener' to 'true' (in 'Essentials'), otherwise it won't be recorded by 'Essentials'.

And when you want to teleport all the players out a world, you may issue commands like that way to make sure all players are teleported:
- /wp tp offline <world> <mark>
- /wp tp online <world> <mark>
- /wp tp online <world> <mark> -> Avoid '/back'.
- /wp tp offline <world> <mark> -> Some may leave the game in between the step 1 to 2.