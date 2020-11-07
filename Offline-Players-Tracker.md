Here is the introduction of the 'offline-players-tracker' in 'config.yml' and the commands '/wp tp offline', '/wp tp untracked'.  
You should simply learn how it works or you may face some problems.

***
**Implementation**

When 'offline-players-tracker.enabled' is 'true', every time a player exit the game, the position will be recorded. And when joining the game, the player will be teleported to the recorded position. The player might be teleported for several times according to 'offline-players-tracker.teleport-times.position-**unchanged**' in file 'config.yml'.  
It is to be noted that only when 'offline-players-tracker.enabled' is 'true', will it record the position, _so if you are not sure, always keep it 'true'._    

And after an operator issuing '/wp tp offline', the record will be changed, then when the player join the game, they will be teleported to the new position. The player may also get teleported for several times, but it's now according to 'offline-players-tracker.teleport-times.position-**changed**'.

In some old versions, you should install the plugin in advance to for fear that some players may not be tracked (because you haven't install the plugin when they that time) and won't be teleported when using '/wp tp offline'. But now the command '/wp tp untracked' was provided, you can teleport those players and make them tracked.

If you don't understand what 'teleport-times' is designed for, just read on.

***
**Basic Functions**

If you just want the basic functions -- to teleport the offline players, you may set the tracker like this:
```yaml
offline-players-tracker:
  enabled: true
  teleport-times:
    position-changed: 1
    position-unchanged: 0 #They won't be teleported.
```
When you want to teleport all the players out a world, you may issue commands like this way to make sure all players are teleported:
- /wp tp offline <world> <mark>
- /wp tp online <world> <mark>
- /wp tp offline <world> <mark> _-> Players may leave the game between the step 1 to 2, so they may haven't gotten teleported, and you should also issue this command quickly, or they might get online again..._

But this will leave a hidden problem -- they might use '/back' to get back. Oh, don't worry, it doesn't means they can get back to a controlled world, just continue reading to know more.
***
**More Functions**

Setting 'teleport-times' bigger could avoid the commands like '/back'.  
We know that players can't use '/back' to get back if the world keeps controlled. But after the world is uncontrolled, the commands like '/back' might teleport them to a place where you don't want them to get in, so the function came into being.  

If you're using 'Essentials' and want this feature, set 'register-back-in-listener' to 'true' (in 'Essentials'), otherwise it won't be recorded by 'Essentials'.  

Then you may set the tracker like this:
```yaml
offline-players-tracker:
  enabled: true
  teleport-times:
    position-changed: 2 #Teleport out firstly, then teleport again to change the '/back' position.
    position-unchanged: 1 #Just change the '/back' position.
```
And when teleport out the players, you may also teleport the online players one more time to avoid their '/back':
- /wp tp offline <world> <mark>
- /wp tp online <world> <mark> 2
- /wp tp offline <world> <mark>