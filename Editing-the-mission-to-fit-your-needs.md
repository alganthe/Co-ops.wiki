## Editing the mission to fit your needs
**Make sure to check from time to time that the mission work properly / you didn't do any typos when doing the following modifications**

### Editing the mission settings
Open `description.ext` and change the missions parameters to whatever floats your boat.
Do NOT edit `CfgRemoteExec`.

For the rest, absolutely everything is under #defines.hpp, follow the instructions in it and you should be all good.

### Changing playable units classes
If you wish to do so do not forget to keep the code that are in their init fields, those are used by derp_misc_gearLimitations to check which class the unit is.