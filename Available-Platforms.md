The next page should be [Commands and Permissions](https://github.com/yueyinqiu/NWorldPermissions/wiki/Commands-and-Permissions).

The package is built on bukkit-1.15.2-R0.1-20200606.093523-114 with java1.8.0_181. And in theory, lower versions are supported.

These versions have been tested by users (so it may not be credible):
- On 1.12.2(Mohist) Tested version(s)：3.1.1(3.1.1_Pre)
- On 1.15.2(Paper/Spigot) Tested version(s)：1.0, 1.1, 2.0.0, 2.0.1, 2.0.2, 2.0.3, 3.0.0, 3.1.0, 3.1.1, 4.0.0, 4.0.1, 4.0.2

You can also test it through these steps: 
1. Get the operator identity;
2. Edit the file 'messages.yml' through a text editor;
3. Issue '/wp reload messages'. Is it available?
4. Issue '/nworldpermissions'. Is it available?
5. Issue '/wp'. Is it available? (If this command is occupied, you can try '/nwp', '/nwdp' or '/worldpermissions')
6. Issue '/wp config'. Is it available?
7. Edit the file 'config.yml', adding a controlled world, and set 'offline-players-tracker.enable' to 'true', 'offline-players-tracker.record-only' to 'false';
8. Issue '/wp reload config';
9. If you are in the controlled world, teleport to another one;
10. Cancel your operator identity and remove the permission 'nworldpermissions.forfreeto.<controlled_world>';
11. Try to teleport to the controlled world. Is it available? (you can just issue '/mv tp <world_name>' by the console if you are using the 'multiverse' plugin)
12. Give yourself the permission 'nworldpermissions.forfreeto.<controlled_world>';
13. Try to teleport to the controlled world again. Is it available? 
14. Get the operator identity;
15. Set the controlled worlds by issuing '/wp config add' and '/wp config remove'. Are they available? (you can just check it by monitoring the file 'config.yml' instead of by teleporting yourself)
16. Try '/wp marks add' 和 '/wp marks remove'. Are they available? (monitoring the file 'marks.yml')
17. Add some marks by issuing '/wp marks add';
18. Edit the file 'marks.yml' to remove the marks, but keep one and change its name;
19. Issue '/wp reload marks'. Is it available?
20. Issue '/wp tp online <the_world_you_are_in> <the_mark_you_kept>'. Are you teleported?
21. Exit the game;
22. Is there a new directory called 'playersData'? Is there a file called '<your_uuid>.yml'? Is a position recorded in the file?
23. Change the position; (you may change the world to make it more obvious，and do not make it the same as the mark)
24. Enter the game. Dose your location changed? (you should disable the similar functions of other plugins in advance, such as 'Authme''s teleporting to the spawn when join)
25. Teleport to another world;
26. Issue '/wp tp offline <the_world_you_are_in> <the_mark_you_kept>'. Does the position in 'playersData/<your_uuid>.yml' changed to the mark?
27. Cancel your operator identity;
28. Issue '/wp config', '/wp marks', '/wp tp' and '/wp reload'. Are they unavailable?
29. Get the permissions as '/wp' shows, issue them again. Are they available now?

If all the answers are 'yes', your version is fully supported, please tell me; If not, you can also tell me with the details, I may modify the plugin to be compatible with them.