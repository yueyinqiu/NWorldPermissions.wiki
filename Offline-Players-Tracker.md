Here is the introduction of the 'offline-players-tracker' in 'config.yml' and the command '/wp tp offline'.

You should simply learn how it works or you may face some problems.
***
Implementation

When 'offline-players-tracker.enabled' is 'true', every time a player exit the game, the position will be recorded, and the player joining the game will be teleported here for 'offline-players-tracker.teleport-times.position-unchanged' times. And after an operator issuing '/wp tp offline', the record will be changed, and when the players join the game, they will be teleported for 'offline-players-tracker.teleport-times.position-changed' times.
***
Basic Function

If you just want to teleport the offline players, it will works if you set like this:
```yaml
offline-players-tracker:
  enabled: true
  teleport-times:
    position-changed: 1
    position-unchanged: 0 #They won't be teleported.
```
***
Basic Function
Setting 'teleport-times' bigger could avoid the commands like '/back'. If you're using 'Essentials' and want this feature, set 'register-back-in-listener' to 'true' (in 'Essentials'), otherwise it won't be recorded by 'Essentials'. And if the player can just get back to the latest location, setting twice for the changed and once for the unchanged is enough, like this:
```yaml
offline-players-tracker:
  enabled: true
  teleport-times:
    position-changed: 2 #Teleport out, then teleport again to change the '/back' postion.
    position-unchanged: 1 #Just change the '/back' postion.
```

And when you want to teleport all the players out a world, you may issue commands like that way to make sure all players are teleported:
- /wp tp offline <world> <mark>
- /wp tp online <world> <mark>
- /wp tp online <world> <mark> -> Avoid '/back'.
- /wp tp offline <world> <mark> -> Some may leave the game between the step 1 to 2.
***

***

***

***
