## Making Co-ops your own

First download and install CBA_A3:
- Latest version of CBA_A3 [click me](https://github.com/CBATeam/CBA_A3/releases)

The executable, batch script, command line that you launch your server with requires: <br/>
`-serverMod "<path to cba>"` <br/>
Otherwise the mission won't work, the clients DO NOT need CBA_A3 nor any mods whatsoever, same for the headless client(s) if you decide to use it/them.

Now we're ready to modify the mission.

**Make sure to check from time to time that the mission work properly / you didn't do any typos when doing the following modifications**

### Modifying default parameters
Open `description.ext` and modify the `default = `entries to whatever floats your boat.

### Adding your community's informations and rules
Open `functions\misc\fn_diary.sqf` and edit the "teamspeak" and "rules" entries.

### Change what players can pick / use.
Open `functions\misc\fn_VA_filter.sqf` and edit the blacklists, those items won't appear in arsenal. <br/>
Open `functions\misc\fn_gearLimitations.sqf` edit the class arrays, those items will directly be removed after leaving arsenal / picking that item / closing inventory (in case someone places it in your backpack)

### Changing the enemies appearing in the mission
Open `initServer.sqf` and change `derp_airReinforcementVehicle` It needs to be an air vehicle(s), the array also support multiple strings, it'll choose a random one every time a new air reinforcement vehicle is created.

Open `functions\core\AI\fn_mainAOSpawnHandler.sqf` and edit the defines and `_AAVehicle`.

Open all the side missions files  (under `functions\side missions`) and edit the vehicles / units being used.

### Adding / removing vehicles from the vehicle handler
Open `initServer.sqf` and go to the bottom of the file, there add or remove the vehicles names and timers or add them.

### Adding / removing side mission rewards
Side mission rewards are all in an array in `functions\core\smRewards.sqf`, simply edit that array, the number next to the class of the reward is a percentage, 0 being 0% and 10 being 100%.
