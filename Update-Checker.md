Here is the introduction of the 'update-checker' in 'config.yml' and the command '/wp version latest'.

***
If you enabled the checker, it will check for the latest version in a regular period.  
If the checker isn't enabled, you can't use the command '/wp version latest'.  
If you use the old version of 'config.yml', it will still be seen not to enable it.

***
The period will be 'update-checker.period'.  
Its unit is ['game tick'](https://minecraft.gamepedia.com/Tick#Game_tick), and it should be setted as a 'long' value.  
If it is set smaller than '1', '36000' will be used instead.

***
The command '/wp reload config' won't affect this, you should restart your server to close it or change its period.