Here are some use cases.

***
**VIP World**
- Create a world called 'VIP';
- Issue '/wp config add VIP';
- Give VIP Group the permission 'nworldpermissions.forfreeto.VIP';
- Done.

***
**Teleport the players out a world**
- Make sure the offline players tracker has been set correctly. (see [Offline Players Tracker](https://github.com/yueyinqiu/NWorldPermissions/wiki/Offline-Players-Tracker))
- Issue '/wp marks add position' to set a mark;
- Issue '/wp tp offline world_res position' to teleport all the online players in the world 'world_res' to the mark;
- Issue '/wp tp online world_res position' to teleport all the online players in that world to the mark;
- Issue '/wp tp online world_res position' to avoid '/back';
- Issue '/wp tp offlineworld_res position' to make sure all the players has teleported;
- Done.
