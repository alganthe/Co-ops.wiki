## Editing the mission to fit your needs
**Make sure to check from time to time that the mission work properly / you didn't do any typos when doing the following modifications**

### Editing the mission settings
Open description.ext and change the missions parameters to whatever floats your boat.
Do NOT edit `CfgRemoteExec`.

### Changing the enemies / SM rewards
Everything you need to know is under defines.hpp

### Changing which vehicles are under the vehicle handler
Open initServer.sqf and go at the bottom of the file and edit the arrays.

derp_vehicleHandler_fnc_vehiclePFH syntax:
```
[ [vehicleVar, number], [vehicleN, N] ] call derp_vehicleHandler_fnc_vehiclePFH;
vehicleVar = vehicle varName (what you write in the name box in the editor).
number = respawn timer in seconds.
```

### Changing the ts and rules diary entries
Open functions\misc\fn_diary.sqf and edit the rules and teamspeak entries, you can use the other entries as example, DO NOT modify those other entries.