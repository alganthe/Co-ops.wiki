## Editing the mission to fit your needs
**Make sure to check from time to time that the mission work properly / you didn't do any typos when doing the following modifications**

### Editing the mission settings
Open `description.ext` and change the missions parameters to whatever floats your boat.
Do NOT edit `CfgRemoteExec`.

### Changing the enemies / SM rewards
Everything you need to modify is under `defines.hpp`, beware this can be mission breaking if you do a typo.

### Changing which vehicles are under the vehicle handler
Open `initServer.sqf` and go at the bottom of the file and edit the arrays.

derp_vehicleHandler_fnc_vehiclePFH syntax:
```
[ [vehicleVar, number], [vehicleN, N] ] call derp_vehicleHandler_fnc_vehiclePFH;
vehicleVar = vehicle varName (what you write in the name box in the editor).
number = respawn timer in seconds.
```

### Changing the ts and rules diary entries
Open `functions\misc\fn_diary.sqf` and edit the rules and teamspeak entries, you can use the other entries as example, DO NOT modify those other entries.

### Changing which gear is showed in arsenal
By default the mission blacklist CSAT and AAF uniforms as well as civilian gear, (not taking into facewear)
If you want to blacklist more stuff open `functions\misc\fn_VA_filter.sqf` and edit `_weaponsBlacklist`, `_itemBlackList` and  `_backpackBlackList`.
This means that the items defined under those won't show up in arsenal, however if the players manage to acquire those by any other mean they can still equip them.

### Changing which gear is limited
Open `functions\misc\fn_gearLimitations.sqf`and edit the arrays, if you desire to restrict a weapon make sure ALL variants of that weapon are in the array (excluding base class)