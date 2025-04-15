<!-- ⚠️ This page was auto-generated, manual changes may be lost in the future. ⚠️ -->

Sometimes in your missions, you'll want to do some scripting of your own, and that's okay. We've prepared some small functions to aid you in your endeavors.

### artillery
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_artillery.sqf">BRM_FMK_fnc_artillery</a></td></tr>
	<tr><td colspan="2">Create a falling CfgAmmo.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Target. If an array, will randomly select one for each shot. (OBJECT / MARKER / POSITION2D / POSITION3D / ARRAY)<br />
		1 - CfgAmmo classname. If an array, will randomly select one for each shot. (STRING / ARRAY)<br />
		2 - (OPTIONAL) Radius around target to target. Array format is [minRadius, maxRadius]. Default 0 (NUMBER / ARRAY)<br />
		3 - (OPTIONAL) Delay, in seconds, between shots. Array format is [minSeconds, randomSeconds] or [minSeconds, midSeconds, maxSeconds]. Default 1 (NUMBER / ARRAY)<br />
		4 - (OPTIONAL) Number of shots. Default 1 (NUMBER)<br />
		5 - (OPTIONAL) CfgSounds classname to play for each shot. Empty string ("") for no sound (STRING / ARRAY / CODE)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;CODE - params ["_ammo", "_cfgAmmo", "_ammoSimulation"]; // Ammo classname, ammo config, and ammo simulation.<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, "F_20mm_white"] call BRM_FMK_fnc_artillery;
[allPlayers, ["F_20mm_white", "F_20mm_Red", "F_20mm_yellow", "F_20mm_green"], 50] call BRM_FMK_fnc_artillery;</code></pre></td></tr>
</table>

### cas
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_cas.sqf">BRM_FMK_fnc_cas</a></td></tr>
	<tr><td colspan="2">Create a plane that does a CAS run on a specified position.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Target. (POSITIONATL / OBJECT)<br />
		1 - Plane classname. (STRING)<br />
		2 - (OPTIONAL) Weapon type bitflags. 1: Gun, 2: Missile, 4: Bomb, 8: Rocket, 16: Cannon. Default 1 (NUMBER)<br />
		3 - (OPTIONAL) Direction, degrees, of the CAS run. -1 for random direction. Default -1 (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[[1800, 1400, 0], "B_Plane_CAS_01_F", 1] call BRM_FMK_fnc_cas; // Gun run from a random direction
[[1800, 1400, 0], "B_Plane_CAS_01_F", 31, 0] call BRM_FMK_fnc_cas; // Gun, Missile, Bomb, Rocket, and/or Cannon run from the South.</code></pre></td></tr>
</table>

### doLog
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_doLog.sqf">BRM_FMK_fnc_doLog</a></td></tr>
	<tr><td colspan="2">Logs or displays any desired value, targeting any desired environment.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Scope or environment where the argument will be logged: "SERVER_ONLY", "CLIENT_ONLY", "LOCAL", "SERVER", "CLIENTS", "ALL" (STRING)<br />
		1 - The type of logging: "HINT", "CHAT", "LOG", "DEBUG" (CHAT + LOG), "F_LOG" (STRING)<br />
		2 - The value or format args to be logged. (ANY)<br />
		3 - Condition for the logging to happen. (BOOL)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["ALL", "HINT", "Loaded the message!"] call BRM_FMK_fnc_doLog;
["LOCAL", "LOG", name player] call BRM_FMK_fnc_doLog;
["SERVER", "F_LOG", "All events initialized."] call BRM_FMK_fnc_doLog;
["LOCAL", "LOG", ["Hello %1!", name player]] call BRM_FMK_fnc_doLog;
["LOCAL", "CHAT", "Debug mode is on!", DEBUG_MODE] call BRM_FMK_fnc_doLog;</code></pre></td></tr>
</table>

### halo
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_halo.sqf">BRM_FMK_fnc_halo</a></td></tr>
	<tr><td colspan="2">HALO drop a unit.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Unit. (OBJECT)<br />
		1 - (OPTIONAL) Altitude, minimum of 500. -1 to not change unit altitude. Default 2000 (NUMBER)<br />
		2 - (OPTIONAL) Parachute backpack classname. Default "B_Parachute" (STRING)<br />
		3 - (OPTIONAL) Altitude to automatically deploy parachute. -1 to not auto-deploy. -2 to auto-deploy immediately. Default -1 (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>player call BRM_FMK_fnc_halo;
[player, 5000] call BRM_FMK_fnc_halo;</code></pre></td></tr>
</table>

### paratroop
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_paratroop.sqf">BRM_FMK_fnc_paratroop</a></td></tr>
	<tr><td colspan="2">Paratroop synchronized or all, if no synchronized, players from a plane at plane's first and only waypoint and deletes plane. Player's should not be placed in the plane.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Vehicle. (OBJECT)<br />
		1 - (OPTIONAL) Static line. If true, causes player parachute to be automatically deployed shortly after leaving aircraft. Default true (BOOLEAN)<br />
		2 - (OPTIONAL) Parachute backpack classname. Default "B_Parachute" (STRING)<br />
		3 - (OPTIONAL) Internal use. Default -1 (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>this call BRM_FMK_fnc_paratroop;
[this, false] call BRM_FMK_fnc_paratroop; // Manual parachute deployment</code></pre></td></tr>
</table>

### reachTarget
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_reachTarget.sqf">BRM_FMK_fnc_reachTarget</a></td></tr>
	<tr><td colspan="2">Executes a callback when all objects have reached the targets.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Objects. (ARRAY of OBJECT|GROUP)<br />
		1 - Targets. (ARRAY of OBJECT|POSITION|MARKER)<br />
		2 - Callback, execution is in unscheduled enviroment. (CODE)<br />
		3 - (OPTIONAL) The maximum distance from the target. Default is 50. (NUMBER)<br />
		4 - (OPTIONAL) Seconds between checking if target has been reached. Default is 1. (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[[myGroupA, myUnitZ], [myTargetObject, "myMarker", [200, 100, 50], [0, 0]], { systemChat "Group A and Unit Z made it to one of the targets!"; }, 100, 5] call BRM_FMK_fnc_reachTarget;</code></pre></td></tr>
</table>

# ai

### garrisonUnits
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/ai/fn_garrisonUnits.sqf">BRM_FMK_fnc_garrisonUnits</a></td></tr>
	<tr><td colspan="2">Teleports the units to random windows of the building(s) within the distance<br />
Faces units in the right direction and orders them to stand up or crouch on a roof<br />
Units will only fill the building to as many positions as there are windows<br />
Multiple buildings can be filled either evenly or to the limit of each sequentially</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - The building(s) nearest this position is used. (ARRAY)<br />
		1 - Array of objects, the units that will garrison the building(s). (ARRAY)<br />
		2 - (OPTIONAL) Radius in which to fill building(s), -1 for only nearest building. Default -1 (SCALAR)<br />
		3 - (OPTIONAL) true to put units on the roof, false for only inside. Default false (BOOLEAN)<br />
		4 - (OPTIONAL) true to fill all buildings in radius evenly, false for one by one. Default false (BOOLEAN)<br />
		5 - (OPTIONAL) true to fill from the top of the building down. Default false (BOOLEAN)<br />
		6 - (OPTIONAL) true to order AI units to move to the position instead of teleporting. Default false (BOOLEAN)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Array of objects, the units that were not garrisoned (ARRAY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[getMarkerPos "myPosition", myArrayOfUnits, -1, true, true] call BRM_FMK_fnc_garrisonUnits</code></pre></td></tr>
</table>

# arrays

### appendIndices
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/arrays/fn_appendIndices.sqf">BRM_FMK_fnc_appendIndices</a></td></tr>
	<tr><td colspan="2">Returns an array of the specified indices appended together.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Source array (ARRAY)<br />
		1 - Indices (ARRAY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Array containing the specified indices appended together (ARRAY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["Hello", "Foo", "World"] = [[["Hello"], ["Foo"], ["Bar"], ["World"]], [0, 1, 3]] call BRM_FMK_fnc_appendIndices;</code></pre></td></tr>
</table>

### verboseArray
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/arrays/fn_verboseArray.sqf">BRM_FMK_fnc_verboseArray</a></td></tr>
	<tr><td colspan="2">Converts an array into an english reading format.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0+ - Item (ANY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Verbosed array (STRING)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["Nife", "Royal", "Knite"] call BRM_FMK_fnc_verboseArray; // "Nife, Royal and Knite"</code></pre></td></tr>
</table>

# deprecated

### getFactionVehicles
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/deprecated/fn_getFactionVehicles.sqf">BRM_FMK_fnc_getFactionVehicles</a> - <strong>DEPRECATED</strong>: Use <a href="#appendIndices">BRM_FMK_fnc_appendIndices</a>.</td></tr>
	<tr><td colspan="2">'Alias' for appendIndices</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Source array (ARRAY)<br />
		1 - Indices (ARRAY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Array containing the specified indices appended together (ARRAY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["Hello", "Foo", "World"] = [[["Hello"], ["Foo"], ["Bar"], ["World"]], [0, 1, 3]] call BRM_FMK_fnc_getFactionVehicles;</code></pre></td></tr>
</table>

### getUnitsArray
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/deprecated/fn_getUnitsArray.sqf">BRM_FMK_fnc_getUnitsArray</a> - <strong>DEPRECATED</strong>: Use: [_side, "units"] call <a href="#getSideInfo">BRM_FMK_fnc_getSideInfo</a></td></tr>
	<tr><td colspan="2">Returns an array containing unit class names for the side</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Side to get the unit class names of. (SIDE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>An array containing unit class names for the side. (ARRAY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[WEST] call BRM_FMK_fnc_getUnitsArray;</code></pre></td></tr>
</table>

### setVehiclesArray
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/deprecated/fn_setVehiclesArray.sqf">BRM_FMK_fnc_setVehiclesArray</a> - <strong>DEPRECATED</strong>: Replace usage with: #include "\broma_framework\loadouts\includes\default-equipment.sqf"</td></tr>
	<tr><td colspan="2">Redundant function, currently used to set default equipment values for backward compatibility.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		Anything. (ANY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Received parameters. (ANY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[] call BRM_FMK_fnc_setVehiclesArray;</code></pre></td></tr>
</table>

# diagnostic

### error
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/diagnostic/fn_error.sqf">BRM_FMK_fnc_error</a></td></tr>
	<tr><td colspan="2">    Display error message.<br />
<br />
    BIS_fnc_error, without restrictions on when error shown/logged.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Formatted message (STRING)<br />
		1+ - (OPTIONAL) additional parameters (ANY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["Player is too far away (%1 metres)", round (player distance [0, 0, 0])] call BRM_FMK_fnc_error;
if (!isServer) exitWith { ["This function must run on the server"] call BRM_FMK_fnc_error };
if (!hasInterface) exitWith { ["This function must not run on a headless machine"] call BRM_FMK_fnc_error };
if (!local _vehicle) exitWith { ["This function must run on the vehicle owner's machine"] call BRM_FMK_fnc_error };</code></pre></td></tr>
</table>

### paramsCheck
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/diagnostic/fn_paramsCheck.sqf">BRM_FMK_fnc_paramsCheck</a></td></tr>
	<tr><td colspan="2">Validate parameters.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0+ - paramN (STRING/ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;STRING: name of the private variable (can be an empty string "", in which case the param is skipped)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;ARRAY format [variableName, expectedDataTypes, expectedValues/customValidation]:<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - variableName: name of the private variable (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - (OPTIONAL) expectedDataTypes: (Optional) checks if passed value is one of listed Data Types. Empty array [] means every data type is accepted. (ARRAY of direct Data Types)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In an Array Data Type, valid sizes of the array can be specified.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 - (OPTIONAL) expectedValues or customValidation (ARRAY/CODE)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ARRAY: Array of expected values - (Optional) array containing valid values for the parameter. Empty array [] means any value is accepted. (ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CODE: Code that returns an array with the format of [valid, error], valid being a BOOLEAN signifying if the value is valid and error is a STRING containing the error text shown when valid is false. _this is the tested value. In the error text, %1 is replaced with the parameter value, %2 is replaced with the parameter value type, and %3 is replaced with the parameter name. (CODE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>true if params are valid, otherwise false. (BOOLEAN)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[["_myNumber", [0]]] call BRM_FMK_fnc_paramsCheck; // Validates _myNumber is a number.
[["_myString", [""], ["a", "b", "c"]]] call BRM_FMK_fnc_paramsCheck; // Validates _myString is a string and is "a", "b", or "c".
[["_myArray", [[2]]]] call BRM_FMK_fnc_paramsCheck; // Validates _myArray is an array containing 2 elements.
[["_myArray", [[2, 4]]]] call BRM_FMK_fnc_paramsCheck; // Validates _myArray is an array containing 2 or 4 elements.
[["_myNumberRange", [0], { [_this > 0 && _this < 10, "%3 must be 1 to 9, got %1"] }]] call BRM_FMK_fnc_paramsCheck; // Validates _myNumberRange is a number between 0 and 10.
[ // All of the above.
    ["_myNumber", [0]],
    ["_myString", [""], ["a", "b", "c"]],
    ["_myArray", [[2]]],
    ["_myArray", [[2, 3]]],
    ["_myNumberRange", [0], { [_this > 0 && _this < 10, "%3 must be 1 to 9, got %1"] }]
] call BRM_FMK_fnc_paramsCheck;</code></pre></td></tr>
</table>

# faction

### getFactionInfo
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/faction/fn_getFactionInfo.sqf">BRM_FMK_fnc_getFactionInfo</a></td></tr>
	<tr><td colspan="2">Get the faction and side of the faction.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - The side or faction name. (STRING)<br />
		1 - (OPTIONAL) The default faction side. (SIDE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>The faction name and side. (ARRAY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["side_a"] call BRM_FMK_fnc_getFactionInfo;
["west"] call BRM_FMK_fnc_getFactionInfo;
["NATO"] call BRM_FMK_fnc_getFactionInfo;</code></pre></td></tr>
</table>

# markers

### newMarker
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/markers/fn_newMarker.sqf">BRM_FMK_fnc_newMarker</a></td></tr>
	<tr><td colspan="2">Creates a marker with the specified settings.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		 0 - (OPTIONAL) Marker locality - true for global. Default false. (BOOLEAN)<br />
		 1 - (OPTIONAL) Name. Default "BRM_FMK_newMarker%d". (ARRAY)<br />
		 2 - (OPTIONAL) Position. Default [0, 0]. (ARRAY)<br />
		 3 - (OPTIONAL) Shape: "ICON", "RECTANGLE", "ELLIPSE" or "POLYLINE". Default "ICON". (STRING)<br />
		 4 - (OPTIONAL) Brush: "Solid", "SolidFull", "Horizontal", "Vertical", "Grid", "FDiagonal", "BDiagonal", "DiagGrid", "Cross", "Border", or "SolidBorder". Default "Solid". (STRING)<br />
		 5 - (OPTIONAL) Type: See https://community.bistudio.com/wiki/Arma_3:_CfgMarkers#Marker_Classes for possible values. Default "". (STRING)<br />
		 6 - (OPTIONAL) Color: See https://community.bistudio.com/wiki/Arma_3:_CfgMarkerColors#Marker_Color_Classes for possible values. Default "Default". (STRING)<br />
		 7 - (OPTIONAL) Size: an array with half width and half height. Default [1, 1]. (ARRAY)<br />
		 8 - (OPTIONAL) Text. Default "". (STRING)<br />
		 9 - (OPTIONAL) Direction, in degrees. Default 0. (NUMBER)<br />
		10 - (OPTIONAL) Alpha: 0 to 1, with 0 being transparent. Default 1. (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>The created marker's name. (STRING)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>	// Create a 50% transparent, solid, blue, 500x500 rectangle at the player's position.
    _mynewMarker = [true, nil, player, "RECTANGLE", "Solid", nil, "ColorBlue", [250, 250], nil, 0, 0.5] call BRM_FMK_fnc_newMarker;

	// Create a 50% transparent, cross, red, 500x500 ellipse at the player's position.
    _markerName = [false, nil, player, "ELLIPSE", "Cross", nil, "ColorRed", [250, 250], nil, 0, 0.5] call BRM_FMK_fnc_newMarker

	// Create a opaque, blue, 1x1 hd_flag labeled "Help us!" at the player's position.
    _markerName = [true, nil, player, nil, nil, "hd_flag", "ColorBlue", [1, 1], "Help us!", 0, 1] call BRM_FMK_fnc_newMarker

	// Create a opaque, red, 0.5x0.5 hd_warning labeled "Enemy infantry" at the position of 'enemy'.
    _markerName = [false, nil, enemy, nil, nil, "hd_warning", "ColorRed", [0.5, 0.5], "Enemy infantry", 0, 0.3] call BRM_FMK_fnc_newMarker</code></pre></td></tr>
</table>

### newMarkerArea
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/markers/fn_newMarkerArea.sqf">BRM_FMK_fnc_newMarkerArea</a></td></tr>
	<tr><td colspan="2">Easier and shorter way to create markers. Makes an area marker.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Locality - "global" or "local" (STRING)<br />
		1 - Position. (ARRAY)<br />
		2 - Type: The area type - "RECTANGLE" or "ELLIPSE" (STRING)<br />
		3 - Brush: Fill: see https://community.bistudio.com/wiki/setMarkerBrush (STRING)<br />
		4 - (OPTIONAL) Color: "ColorRed", "ColorBlue" etc. (STRING)<br />
		5 - (OPTIONAL) Size: an array with the width and the height, 1 being the default. (ARRAY)<br />
		6 - (OPTIONAL) Direction in degrees. (NUMBER)<br />
		7 - (OPTIONAL) Opacity, from 0 to 1. (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Object of the marker created. (MARKER)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    _mynewMarker = ["global", (getPos player), "RECTANGLE", "Solid", "ColorBlue", [250,250], 0, 0.5] call BRM_FMK_fnc_newMarkerArea

    _mynewMarker = ["local", (getPos player), "ELLIPSE", "Cross", "ColorRed", [250,250], 0, 0.5] call BRM_FMK_fnc_newMarkerArea</code></pre></td></tr>
</table>

### newMarkerIcon
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/markers/fn_newMarkerIcon.sqf">BRM_FMK_fnc_newMarkerIcon</a></td></tr>
	<tr><td colspan="2">Easier and shorter way to create markers. Makes an icon marker.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Locality - "global" or "local" (STRING)<br />
		1 - Position. (ARRAY)<br />
		2 - Type: The marker's icon. See https://community.bistudio.com/wiki/Arma_3:_CfgMarkers#Marker_Classes (STRING)<br />
		3 - (OPTIONAL) Color: "ColorRed", "ColorBlue" etc. (STRING)<br />
		4 - (OPTIONAL) Text. (STRING)<br />
		5 - (OPTIONAL) Size: an array with the width and the height, 1 being the default. (ARRAY)<br />
		6 - (OPTIONAL) Direction in degrees. (NUMBER)<br />
		7 - (OPTIONAL) Opacity, from 0 to 1. (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Object of the marker created. (MARKER)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    _mynewMarker = ["global", (getPos player), "hd_flag", "ColorBlue", "Help us!", [1,1], 0, 1] call BRM_FMK_fnc_newMarkerIcon

    _mynewMarker = ["local", (getPos enemy), "hd_warning", "ColorRed", "Enemy infantry", [0.5,0.5], 0, 0.3] call BRM_FMK_fnc_newMarkerIcon</code></pre></td></tr>
</table>

# missions

### callEnding
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/missions/deprecated/fn_callEnding.sqf">BRM_FMK_fnc_callEnding</a> - <strong>DEPRECATED</strong>: Use <a href="#endMission">BRM_FMK_fnc_endMission</a>.</td></tr>
	<tr><td colspan="2">This function will effectively end the mission and call other ending events.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Ending event that should be called (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["victory"] call BRM_FMK_fnc_callEnding</code></pre></td></tr>
</table>

### endMission
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/missions/fn_endMission.sqf">BRM_FMK_fnc_endMission</a></td></tr>
	<tr><td colspan="2">End the mission.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - End classname, defined in BRM_FMK >> Endings in mission or addon config (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["victory"] call BRM_FMK_fnc_endMission</code></pre></td></tr>
</table>

### initAI
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/missions/deprecated/fn_initAI.sqf">BRM_FMK_fnc_initAI</a> - <strong>DEPRECATED</strong>: Remove usage.</td></tr>
	<tr><td colspan="2">Initializes an AI unit with their loadout and environment variables.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Target unit. (OBJECT)<br />
		1 - Faction the unit belongs to. (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[aiUnit, "SLA"] call BRM_FMK_fnc_initAI;
[this, "RACS"] call BRM_FMK_fnc_initAI;</code></pre></td></tr>
</table>

# plugins

### isPluginActive
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/plugins/fn_isPluginActive.sqf">BRM_FMK_fnc_isPluginActive</a></td></tr>
	<tr><td colspan="2">Check if a framework plugin is active.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Plugin class name (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>true if plugin is active, otherwise false. (BOOLEAN)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[] call BRM_FMK_fnc_isPluginActive</code></pre></td></tr>
</table>

# position

### distance
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/position/fn_distance.sqf">BRM_FMK_fnc_distance</a></td></tr>
	<tr><td colspan="2">Get distance between two entities.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
		1 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>distance (NUMBER)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, target] call BRM_FMK_fnc_distance;</code></pre></td></tr>
</table>

### distance2D
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/position/fn_distance2D.sqf">BRM_FMK_fnc_distance2D</a></td></tr>
	<tr><td colspan="2">Get 2D distance between two entities.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
		1 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>2D distance (NUMBER)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, target] call BRM_FMK_fnc_distance2D;</code></pre></td></tr>
</table>

### distance2DSqr
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/position/fn_distance2DSqr.sqf">BRM_FMK_fnc_distance2DSqr</a></td></tr>
	<tr><td colspan="2">Get 2D squared distance between two entities.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
		1 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>2D squared distance (NUMBER)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, target] call BRM_FMK_fnc_distance2DSqr;</code></pre></td></tr>
</table>

### distanceSqr
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/position/fn_distanceSqr.sqf">BRM_FMK_fnc_distanceSqr</a></td></tr>
	<tr><td colspan="2">Get squared distance between two entities.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
		1 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / CONTROL / WAYPOINT / ARRAY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>squared distance (NUMBER)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, target] call BRM_FMK_fnc_distanceSqr;</code></pre></td></tr>
</table>

### getPos
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/position/fn_getPos.sqf">BRM_FMK_fnc_getPos</a></td></tr>
	<tr><td colspan="2">Get position of an entity.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Entity (OBJECT / GROUP / MARKER / LOCATION / POSITION / WAYPOINT / ARRAY)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>OBJECT / GROUP / MARKER / LOCATION / WAYPOINT: ASL position
ARRAY:
    []: [0, 0, 0]
    [n]: ASL position for [n, n]
    [x, y]: ASL position for [x, y]
    [x, y, z(, ...)]: [x, y, z]
(POSITION)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>player call BRM_FMK_fnc_getPos;</code></pre></td></tr>
</table>

# sides

### checkCasualties
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/sides/fn_checkCasualties.sqf">BRM_FMK_fnc_checkCasualties</a></td></tr>
	<tr><td colspan="2">Executes a callback when a specified percent of players, on a specified side, are dead.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Side. (SIDE)<br />
		1 - Percentage, 0 to 1. (NUMBER)<br />
		2 - Callback, execution is in unscheduled enviroment. (CODE)<br />
		3 - (OPTIONAL) Seconds between checking if percentage has been reached. Default is 5. (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[WEST, 1, { systemChat "Blufor, game over man."; }, 10] call BRM_FMK_fnc_checkCasualties;
[EAST, 0.65, { systemChat "65% of Opfor have died!"; }] call BRM_FMK_fnc_checkCasualties;</code></pre></td></tr>
</table>

### getSideInfo
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/sides/fn_getSideInfo.sqf">BRM_FMK_fnc_getSideInfo</a></td></tr>
	<tr><td colspan="2">Returns the relevant information about any side.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Side whose information should be returned. (SIDE)<br />
		1 - The type of information: "faction", "side", "color", "name", "skill", "callsigns", "units", "vehicles", "objects", or "dacCamps" (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>The requested information. (ANY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[west, "callsigns"] call BRM_FMK_fnc_getSideInfo;
[east, "name"] call BRM_FMK_fnc_getSideInfo;
[resistance, "faction"] call BRM_FMK_fnc_getSideInfo;</code></pre></td></tr>
</table>

# sounds

### getMusic
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/sounds/fn_getMusic.sqf">BRM_FMK_fnc_getMusic</a></td></tr>
	<tr><td colspan="2">Returns available music.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		None.<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Available music. (ARRAY)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>call BRM_FMK_fnc_getMusic;</code></pre></td></tr>
</table>

### playCfgSound
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/sounds/fn_playCfgSound.sqf">BRM_FMK_fnc_playCfgSound</a></td></tr>
	<tr><td colspan="2">playSound3D with CfgSound support.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - CfgSound classname to play. (STRING)<br />
		1 - Object or ASL position to play the sound at. (OBJECT / POSITION)<br />
		2 - (OPTIONAL) Simulate the sound being played inside a building or similar. Default false (BOOLEAN)<br />
		3 - (OPTIONAL) Start offset, in seconds. Default 0 (NUMBER)<br />
		4 - (OPTIONAL) Play sound locally. Default false (BOOLEAN)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, "alert"] call BRM_FMK_fnc_playCfgSound;</code></pre></td></tr>
</table>

### playGlobal
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/sounds/fn_playGlobal.sqf">BRM_FMK_fnc_playGlobal</a></td></tr>
	<tr><td colspan="2">Plays a track global to all players.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Track. (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["LeadTrack01_F"] call BRM_FMK_fnc_playGlobal</code></pre></td></tr>
</table>

# spectator

### isSpectating
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/spectator/fn_isSpectating.sqf">BRM_FMK_fnc_isSpectating</a></td></tr>
	<tr><td colspan="2">Get if player is spectating.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		None<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>true if spectating, otherwise false. (BOOLEAN)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[] call BRM_FMK_fnc_isSpectating;</code></pre></td></tr>
</table>

### setSpectating
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/spectator/fn_setSpectating.sqf">BRM_FMK_fnc_setSpectating</a></td></tr>
	<tr><td colspan="2">Start or stop spectating.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - true to start, false to stop (BOOLEAN)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[true] call BRM_FMK_fnc_setSpectating;</code></pre></td></tr>
</table>

# strings

### formatElapsedTime
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/strings/fn_formatElapsedTime.sqf">BRM_FMK_fnc_formatElapsedTime</a></td></tr>
	<tr><td colspan="2">Formats time, in seconds, according to a format.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Seconds to format. (NUMBER)<br />
		1 - The format, consisting of the following seperated by a colon (:): Default "H:MM:SS". (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;S.MS - seconds.milliseconds<br />
		&nbsp;&nbsp;&nbsp;&nbsp;S - seconds<br />
		&nbsp;&nbsp;&nbsp;&nbsp;M - minutes<br />
		&nbsp;&nbsp;&nbsp;&nbsp;H - hours<br />
		&nbsp;&nbsp;&nbsp;&nbsp;D - days<br />
		&nbsp;&nbsp;&nbsp;&nbsp;T - months<br />
		2 - Return type: "", "array", or "long". Default "". (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Formatted time (STRING)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[time, "M:SS.MS"] call BRM_FMK_fnc_formatElapsedTime; // "3:38.847"
[time, "D:HH:MM:SS"] call BRM_FMK_fnc_formatElapsedTime; // "0:00:03:38"
[time, "DD:HH:MM:SS"] call BRM_FMK_fnc_formatElapsedTime; // "00:00:03:38"
[time, "DD:HH:MM:SS", "array"] call BRM_FMK_fnc_formatElapsedTime; // ["00", "00", "03", "38"]
[time, "DD:HH:MM:SS", "long"] call BRM_FMK_fnc_formatElapsedTime; // "3 minutes and 38 seconds"</code></pre></td></tr>
</table>

# tasks

### createTask
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/tasks/fn_createTask.sqf">BRM_FMK_fnc_createTask</a></td></tr>
	<tr><td colspan="2">Create a task.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Who will receive the task. (SIDE/GROUP/OBJECT)<br />
		1 - ID of the task or array in the format [ID, parent ID]. (STRING/ARRAY)<br />
		2 - Priority. (NUMBER)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0: Primary, completion required to complete mission and failure causes mission failure.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1: Secondary, completion or failure required to complete mission.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2: Abortive, failure causes mission failure.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;3: Optional, outcome doesn't affect mission outcome.<br />
		3 - Title, description, and type. (ARRAY/STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;ARRAY:<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - Title. (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - Description. (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2 - Type: https://community.bistudio.com/wiki/Arma_3:_Task_Framework#Task_Icons (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;STRING: CfgTaskDescriptions class name. If empty string, task ID is used.<br />
		4 - Position. Use null object, empty string, or empty array for no position: objNull, "", [] (OBJECT/STRING/POSITION/ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;OBJECT: Position will change with object movement.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;STRING: Marker name. Position doesn't change if marker is moved.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;ARRAY:<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0 - Object (OBJECT)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1 - Position update (ARRAY/NUMBER/BOOLEAN)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NUMBER: Seconds between updating the task position<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ARRAY: Random seconds between updating the task position. [min, max] or [min, mid, max]<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BOOLEAN: Use owner's knowledge of the object.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;POSITION: [x, y] or [x, y, z]<br />
		5 - Conditions. (ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0 - Completion. (CODE/STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1 - (OPTIONAL) Failure. Default {false} (CODE/STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2 - (OPTIONAL) Assignment. Default {true} (CODE/STRING)<br />
		6 - (OPTIONAL) Event callbacks. (ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0 - (OPTIONAL) Completed. Default {} (CODE/STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1 - (OPTIONAL) Failed. Default {} (CODE/STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2 - (OPTIONAL) Assigned. Default {} (CODE/STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    [side_a_side, "aKillVIP", 1,
        ["Kill the VIP.", "We need to make sure he doesn't spill the beans.", "kill"], vip,
        [{ !alive vip }, { vipEscaped }],
        [{ vipKilled = true; }, { hint "Oops, something bad is going to happen!"; }]
    ] call BRM_FMK_fnc_createTask;

    [side_a_side, "aCleanup", 2,
        ["Clean the Beans.", "Clean up the spilt beans.", "destroy"], objNull,
        [{ beansCleaned }, { false }, { vipEscaped }]
    ] call BRM_FMK_fnc_createTask;</code></pre></td></tr>
</table>

### newTask
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/tasks/fn_newTask.sqf">BRM_FMK_fnc_newTask</a> - <strong>DEPRECATED</strong>: Use <a href="#createTask">BRM_FMK_fnc_createTask</a>.</td></tr>
	<tr><td colspan="2">Adds a new task.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Assignees: who will the task be assigned to. (SIDE/GROUP/UNIT)<br />
		1 - The ID of the task or array in the format [id, parent id]. (STRING/ARRAY)<br />
		2 - The details of the task. (ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0 - Task title. (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1 - Description. (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2 - The Type of the Task (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;See https://community.bistudio.com/wiki/Arma_3:_Task_Framework#Task_Icons for task types<br />
		&nbsp;&nbsp;&nbsp;&nbsp;3 - Position of the Task (POSITION/OBJECT/STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;No position will be shown if an empty array/string or null object.<br />
		3 - Conditions. (ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0 - Condition for assignment. (STRING, but must evaluate to BOOLEAN)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1 - Condition for completion. (STRING, but must evaluate to BOOLEAN)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2 - Condition for failure. (STRING, but must evaluate to BOOLEAN)<br />
		4 - Task priority. (NUMBER)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2 - Primary, completion required to complete mission and failure causes mission failure.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1 - Secondary, completion or failure required to complete mission.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;3 - Abortive, failure causes mission failure.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0 - Optional, outcome doesn't affect mission outcome.<br />
		5 - Task event callback. (ARRAY)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0 - Code executed when the task is assigned to the players. (STRING, but must evaluate to CODE)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1 - Code executed whenever the mission is completed. (STRING, but must evaluate to CODE)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2 - Code executed whenever the mission fails.<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[
    side_a_side,
    "newTaskVIPKill",
    "destroy",
    (getPos VIP),
    ["Kill the VIP.",
    "We need to make sure he doesn't spills the beans."],
    ["(true)","!(alive VIP)", "(VIPhasEscaped)"],
    1,
    ["","goodVariable = true","hint 'Oops, something bad is going to happen!"]
] spawn BRM_FMK_fnc_newTask;</code></pre></td></tr>
</table>

### setTask
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/tasks/fn_setTask.sqf">BRM_FMK_fnc_setTask</a></td></tr>
	<tr><td colspan="2">Sets a task's state over the network.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Task ID (STRING)<br />
		1 - Desired state (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>true if task exists and state was changed. (BOOLEAN)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["myTaskID", "FAILED"] call BRM_FMK_fnc_setTask</code></pre></td></tr>
</table>

# triggers

### callCodeArea
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/triggers/fn_callCodeArea.sqf">BRM_FMK_fnc_callCodeArea</a></td></tr>
	<tr><td colspan="2">Executes code on all units inside a trigger area. Call this from a trigger init field.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - thisTrigger (TRIGGER)<br />
		1 - Filter (STRING that evaluates as an EXPRESSION / CODE that returns BOOLEAN)<br />
		2 - Code to be executed (STRING that evaluates as CODE / CODE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    ON A TRIGGER'S INIT FIELD (make sure you set the condition to TRUE):

    _nul = [thisTrigger, "(side _x == east)", "[_x, 'side_b'] call BRM_FMK_fnc_initAI"] spawn BRM_FMK_fnc_callCodeArea
    _nul = [thisTrigger, "(side _x == civilian) && (alive _x)", "[_x, 'RACS'] call BRM_FMK_fnc_initAI"] spawn BRM_FMK_fnc_callCodeArea</code></pre></td></tr>
</table>

# ui

### colorToHex
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/ui/fn_colorToHex.sqf">BRM_FMK_fnc_colorToHex</a></td></tr>
	<tr><td colspan="2">Converts a CfgMarkerColors name to its hexadecimal equivalent.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Color name (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;black, grey, red, brown, orange, yellow, khaki, green, blue, pink, white,<br />
		&nbsp;&nbsp;&nbsp;&nbsp;west, east, guer, civ, unknown, blufor, opfor, independent, civilian,<br />
		&nbsp;&nbsp;&nbsp;&nbsp;or another CfgMarkerColors classname without the 'Color' prefix<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Color hex code (STRING)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>myColor = ["red"] call BRM_FMK_fnc_colorToHex</code></pre></td></tr>
</table>

### showText
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/ui/fn_showText.sqf">BRM_FMK_fnc_showText</a></td></tr>
	<tr><td colspan="2">Shows text in an organized and timed fashion.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		n Screens to display (ARRAY):<br />
		&nbsp;&nbsp;&nbsp;&nbsp;0 - Text to show (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;1 - Type of title (STRING)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;2 - How long to display (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>All titles have been displayed. (BOOLEAN)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[
    ["This is an intro...", "BLACK FADED", 3],
    ["And it just ended!", "PLAIN", 5]
] spawn BRM_FMK_fnc_showText</code></pre></td></tr>
</table>

# unit

### alive
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/unit/fn_alive.sqf">BRM_FMK_fnc_alive</a></td></tr>
	<tr><td colspan="2">Check if a unit is alive.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Unit (OBJECT)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>true if alive, otherwise false. (BOOLEAN)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>player call BRM_FMK_fnc_alive</code></pre></td></tr>
</table>

### disableObject
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/unit/fn_disableObject.sqf">BRM_FMK_fnc_disableObject</a></td></tr>
	<tr><td colspan="2">Hide and disable simulation of an object.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Object (OBJECT)<br />
		0 - Disable (BOOLEAN)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, true] call BRM_FMK_fnc_disableObject</code></pre></td></tr>
</table>

### respawn
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/unit/fn_respawn.sqf">BRM_FMK_fnc_respawn</a></td></tr>
	<tr><td colspan="2">Respawn a specific player, a number of players, or a specific side.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Player, player's in-game name, amount of players, or a side to revive. (OBJECT/STRING/NUMBER/SIDE)<br />
		1 - (OPTIONAL) Varies depending on first parameter type: (NUMBER)<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OBJECT/STRING/NUMBER: How many lives they will get. Default mission parameter.<br />
		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SIDE: Amount of players to respawn. Default mission parameter.<br />
		2 - (OPTIONAL) SIDE only: How many lives they will get. Default mission parameter. (NUMBER)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    [player] call BRM_FMK_fnc_respawn; // Respawn the player
    ["Nife"] call BRM_FMK_fnc_respawn; // Respawn a player named "Nife"
    [-1] call BRM_FMK_fnc_respawn; // Respawn all players
    [4] call BRM_FMK_fnc_respawn; // Respawn 4 players
    [side_a_side] call BRM_FMK_fnc_respawn; // Respawn players on Side A

    ["Nife", 2] call BRM_FMK_fnc_respawn; // Respawn a player named "Nife" with 2 lives
    [4, 1] call BRM_FMK_fnc_respawn; // Respawn 4 players with 1 life
    [BLUFOR, 5] call BRM_FMK_fnc_respawn; // Respawn 5 players on the BLUFOR side
    [side_a_side, 10, 1] call BRM_FMK_fnc_respawn; // Respawn 10 players on Side A with 1 life</code></pre></td></tr>
</table>

### unitFromName
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/unit/fn_unitFromName.sqf">BRM_FMK_fnc_unitFromName</a></td></tr>
	<tr><td colspan="2">Gets a unit's object from its name.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Name (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Unit (OBJECT)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["Nife"] call BRM_FMK_fnc_unitFromName</code></pre></td></tr>
</table>

# vehicle

### respawnVehicle
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/vehicle/fn_respawnVehicle.sqf">BRM_FMK_fnc_respawnVehicle</a></td></tr>
	<tr><td colspan="2">Set a vehicle to respawn.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Vehicle. (OBJECT)<br />
		1 - (OPTIONAL) code executed on current and respawned vehicles. _this being the vehicle. Default {}. (CODE)<br />
		2 - (OPTIONAL) number of times the vehicle can be respawned. Default -1, unlimited. (NUMBER)<br />
		3 - (OPTIONAL) respawn delay, in seconds. Default -1, 3DEN vehicle respawn delay/description.ext respawnVehicleDelay. (NUMBER)<br />
		4 - (OPTIONAL) delete old wreck after respawn. Default false. (BOOLEAN)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[this] call BRM_FMK_fnc_respawnVehicle;
[this, { [_this, "blufor", ["medical", "ammo", "radio", "at"]] call BRM_FMK_fnc_assignCargo; }] call BRM_FMK_fnc_respawnVehicle;
[this, { [_this, "blufor", ["medical", "ammo", "radio", "at"]] call BRM_FMK_fnc_assignCargo; }, 5] call BRM_FMK_fnc_respawnVehicle;
[this, { [_this, "blufor", ["medical", "ammo", "radio", "at"]] call BRM_FMK_fnc_assignCargo; }, -1, 5] call BRM_FMK_fnc_respawnVehicle;
[this, { [_this, "blufor", ["medical", "ammo", "radio", "at"]] call BRM_FMK_fnc_assignCargo; }, -1, 5, true] call BRM_FMK_fnc_respawnVehicle;</code></pre></td></tr>
</table>

# weapons

### isDisposableLauncher
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/weapons/fn_isDisposableLauncher.sqf">BRM_FMK_fnc_isDisposableLauncher</a></td></tr>
	<tr><td colspan="2">Check if a launcher is disposable.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Launcher class name. (STRING)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>true if the launcher is disposable, otherwise false. (BOOLEAN)</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>"launch_nlaw_f" call BRM_FMK_fnc_isDisposableLauncher;</code></pre></td></tr>
</table>

# zeus

### z_setAll
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/zeus/fn_z_setAll.sqf">BRM_FMK_fnc_z_setAll</a></td></tr>
	<tr><td colspan="2">Changes the relevant attributes of all units currently selected by Zeus.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Loadout (STRING)<br />
		1 - Skill (NUMBER)<br />
		2 - Combat mode (STRING)<br />
		3 - Behavior (STRING)<br />
		4 - (OPTIONAL) Side to filter units. (SIDE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    While in Zeus mode, select the desired units first.

    ["RACS", 0.3, "GREEN", "ALERT", west] spawn BRM_FMK_fnc_z_setMode</code></pre></td></tr>
</table>

### z_setLoadout
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/zeus/fn_z_setLoadout.sqf">BRM_FMK_fnc_z_setLoadout</a></td></tr>
	<tr><td colspan="2">Changes the loadout of all units currently selected by Zeus.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Loadout (STRING)<br />
		1 - (OPTIONAL) Side to filter units. (SIDE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    While in Zeus mode, select the desired units first.

    ["SLA"] spawn BRM_FMK_fnc_z_setLoadout
    ["RACS", west] spawn BRM_FMK_fnc_z_setLoadout</code></pre></td></tr>
</table>

### z_setMode
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/zeus/fn_z_setMode.sqf">BRM_FMK_fnc_z_setMode</a></td></tr>
	<tr><td colspan="2">Changes the combat mode of all units currently selected by Zeus.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Combat mode (STRING)<br />
		1 - Behavior (STRING)<br />
		2 - (OPTIONAL) Side to filter units. (SIDE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    While in Zeus mode, select the desired units first.

    ["GREEN", "SAFE"] spawn BRM_FMK_fnc_z_setMode
    ["RED", "STEALTH", east] spawn BRM_FMK_fnc_z_setMode</code></pre></td></tr>
</table>

### z_setSkill
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/zeus/fn_z_setSkill.sqf">BRM_FMK_fnc_z_setSkill</a></td></tr>
	<tr><td colspan="2">Changes the skill of all units currently selected by Zeus.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Skill (NUMBER)<br />
		1 - (OPTIONAL) Side to filter units. (SIDE)<br />
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>    While in Zeus mode, select the desired units first.

    [1] spawn BRM_FMK_fnc_z_setLoadout
    [0.5, west] spawn BRM_FMK_fnc_z_setLoadout</code></pre></td></tr>
</table>
