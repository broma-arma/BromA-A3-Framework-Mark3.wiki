Sometimes in your missions, you'll want to do some scripting of your own, and that's okay. We've prepared some small functions to aid you in your endeavors.

***

### addIfNew
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_addIfNew.sqf">BRM_FMK_fnc_addIfNew</a> - <strong>DEPRECATED</strong>: Use <a href="https://community.bistudio.com/wiki/pushBackUnique">pushBackUnique</a>.</td></tr>
	<tr><td colspan="2">Adds an item to an array if it doesn't currently exists in it - otherwise replaces the current index.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Item to add (ANY)<br />
		1 - Array (ARRAY)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Index of the item.</td></tr></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["Nife", myArrayOfPlayers] call BRM_FMK_fnc_addIfNew</code></pre></td></tr>
</table>

***

### appendIndices
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_appendIndices.sqf">BRM_FMK_fnc_appendIndices</a></td></tr>
	<tr><td colspan="2">Returns an array of the specified indices appended together.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Source array (ARRAY)<br />
		1 - Indices (ARRAY)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Array containing the specified indices appended together (ARRAY)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[[["Hello"], ["Foo"], ["Bar"], ["World"]], [0, 1, 3]] call BRM_FMK_fnc_appendIndices; // ["Hello", "Foo", "World"]</code></pre></td></tr>
</table>

***

### callCodeArea
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_callCodeArea.sqf">BRM_FMK_fnc_callCodeArea</a></td></tr>
	<tr><td colspan="2">Executes code on all units inside a trigger area. Call this from a trigger init field.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - thisTrigger (TRIGGER)<br />
		1 - Filter (STRING that evaluates as an EXPRESSION / CODE that returns BOOLEAN)<br />
		2 - Code to be executed (STRING that evaluates as CODE / CODE)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>// ON A TRIGGER'S INIT FIELD (make sure you set the condition to TRUE):
_nul = [thisTrigger, "(side _x == east)", "[_x, 'side_b'] call BRM_fnc_initAI"] spawn BRM_FMK_fnc_callCodeArea;
_nul = [thisTrigger, "(side _x == civilian) && (alive _x)", "[_x, 'RACS'] call BRM_fnc_initAI"] spawn BRM_FMK_fnc_callCodeArea;</code></pre></td></tr>
</table>

***

### colorToHex
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_colorToHex.sqf">BRM_FMK_fnc_colorToHex</a></td></tr>
	<tr><td colspan="2">Converts a CfgMarkerColors name to its hexadecimal equivalent.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Color name (STRING)<br />
			CfgMarkerColors classname without the 'Color' prefix: <pre>black, grey, red, brown, orange, yellow, khaki, green, blue, pink, white, west, east, guer, civ, unknown, blufor, opfor, independent, civilian</pre>
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Color hex code (STRING)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>_myColor = ["red"] call BRM_FMK_fnc_colorToHex;</code></pre></td></tr>
</table>

***

### garrisonUnits
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_garrisonUnits.sqf">BRM_FMK_fnc_garrisonUnits</a></td></tr>
	<tr><td colspan="2">Teleports the units to random windows of the building(s) within the distance. Faces units in the right direction and orders them to stand up or crouch on a roof. Units will only fill the building to as many positions as there are windows. Multiple buildings can be filled either evenly or to the limit of each sequentially</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - The building(s) nearest this position is used. (ARRAY)<br />
		1 - Array of objects, the units that will garrison the building(s). (ARRAY)<br />
		2 - (OPTIONAL) Radius in which to fill building(s), -1 for only nearest building. Default -1 (SCALAR)<br />
		3 - (OPTIONAL) true to put units on the roof, false for only inside. Default false (BOOLEAN)<br />
		4 - (OPTIONAL) true to fill all buildings in radius evenly, false for one by one. Default false (BOOLEAN)<br />
		5 - (OPTIONAL) true to fill from the top of the building down. Default false (BOOLEAN)<br />
		6 - (OPTIONAL) true to order AI units to move to the position instead of teleporting. Default false (BOOLEAN)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Array of objects, the units that were not garrisoned (ARRAY)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[getMarkerPos "myPosition", myArrayOfUnits, -1, true, true] call BRM_FMK_fnc_garrisonUnits;</code></pre></td></tr>
</table>

***

### getFactionVehicles
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_getFactionVehicles.sqf">BRM_FMK_fnc_getFactionVehicles</a> - <strong>DEPRECATED</strong>: Use <a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/wiki/API-Functions#appendIndices">BRM_FMK_fnc_appendIndices</a>.</td></tr>
	<tr><td colspan="2">'Alias' for appendIndices</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Source array (ARRAY)<br />
		1 - Indices (ARRAY)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Array containing the specified indices appended together (ARRAY)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[[["Hello"], ["Foo"], ["Bar"], ["World"]], [0, 1, 3]] call BRM_FMK_fnc_getFactionVehicles; // ["Hello", "Foo", "World"]</code></pre></td></tr>
</table>

***

### getGear
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_getGear.sqf">BRM_FMK_fnc_getGear</a> - <strong>DEPRECATED</strong>: Use <a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/wiki/API-Functions#getUnitLoadout">getUnitLoadout</a>.</td></tr>
	<tr><td colspan="2">Returns an array containing all items of a given unit</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - A player object. (OBJECT)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>An array containing all inventory items. (ARRAY)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player] call BRM_FMK_fnc_getGear;</code></pre></td></tr>
</table>

***

### getSideInfo
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_getSideInfo.sqf">BRM_FMK_fnc_getSideInfo</a></td></tr>
	<tr><td colspan="2">Returns the relevant information about any side.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Side whose information should be returned. (SIDE)<br />
		1 - The type of information: "faction", "side", "color", "name", "skill", "callsigns", "units", "vehicles", "objects", or "dacCamps" (STRING)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>The requested information. (ANY)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[west, "callsigns"] call BRM_FMK_fnc_getSideInfo;
[east, "name"] call BRM_FMK_fnc_getSideInfo;
[resistance, "faction"] call BRM_FMK_fnc_getSideInfo;</code></pre></td></tr>
</table>

***

### getUnitsArray
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_getUnitsArray.sqf">BRM_FMK_fnc_getUnitsArray</a> - <strong>DEPRECATED</strong>: Use <a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/wiki/API-Functions#getSideInfo">BRM_FMK_fnc_getSideInfo</a>.</td></tr>
	<tr><td colspan="2">Returns an array containing unit class names for the side</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Side to get the unit class names of. (SIDE)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>An array containing unit class names for the side. (ARRAY)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[WEST] call BRM_FMK_fnc_getUnitsArray;</code></pre></td></tr>
</table>

***

### newMarker
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_newMarker.sqf">BRM_FMK_fnc_newMarker</a></td></tr>
	<tr><td colspan="2">Creates a marker with the specified settings.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - (OPTIONAL) Marker locality - true for global. Default false. (BOOLEAN)<br />
		1 - (OPTIONAL) Name. Default "BRM_FMK_newMarker%d". (ARRAY)<br />
		2 - (OPTIONAL) Position. Default [0, 0]. (ARRAY)<br />
		3 - (OPTIONAL) Shape: "ICON", "RECTANGLE", "ELLIPSE" or "POLYLINE". Default "ICON". (STRING)<br />
		4 - (OPTIONAL) Brush: "Solid", "SolidFull", "Horizontal", "Vertical", "Grid", "FDiagonal", "BDiagonal", "DiagGrid", "Cross", "Border", or "SolidBorder". Default "Solid". (STRING)<br />
		5 - (OPTIONAL) Type: See https://community.bistudio.com/wiki/cfgMarkers#ArmA_3 for possible values. Default "". (STRING)<br />
		6 - (OPTIONAL) Color: See https://community.bistudio.com/wiki/CfgMarkerColors_Arma_3 for possible values. Default "Default". (STRING)<br />
		7 - (OPTIONAL) Size: an array with half width and half height. Default [1, 1]. (ARRAY)<br />
		8 - (OPTIONAL) Text. Default "". (STRING)<br />
		9 - (OPTIONAL) Direction, in degrees. Default 0. (NUMBER)<br />
	   10 - (OPTIONAL) Alpha: 0 to 1, with 0 being transparent. Default 1. (NUMBER)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>The created marker's name. (STRING)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>// Create a 50% transparent, solid, blue, 500x500 rectangle at the player's position.
_mynewMarker = [true, nil, player, "RECTANGLE", "Solid", nil, "ColorBlue", [250, 250], nil, 0, 0.5] call BRM_FMK_fnc_newMarker;

// Create a 50% transparent, cross, red, 500x500 ellipse at the player's position.
_markerName = [false, nil, player, "ELLIPSE", "Cross", nil, "ColorRed", [250, 250], nil, 0, 0.5] call BRM_FMK_fnc_newMarker;

// Create a opaque, blue, 1x1 hd_flag labeled "Help us!" at the player's position.
_markerName = [true, nil, player, nil, nil, "hd_flag", "ColorBlue", [1, 1], "Help us!", 0, 1] call BRM_FMK_fnc_newMarker;

// Create a opaque, red, 0.5x0.5 hd_warning labeled "Enemy infantry" at the position of 'enemy'.
_markerName = [false, nil, enemy, nil, nil, "hd_warning", "ColorRed", [0.5, 0.5], "Enemy infantry", 0, 0.3] call BRM_FMK_fnc_newMarker;</code></pre></td></tr>
</table>

***

### newMarkerArea
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_newMarkerArea.sqf">BRM_FMK_fnc_newMarkerArea</a></td></tr>
	<tr><td colspan="2">Easier and shorter way to create markers. Makes an area marker.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Locality - "global" or "local" (STRING)<br />
		1 - Position. (ARRAY)<br />
		2 - Type: The area type - "RECTANGLE" or "ELLIPSE" (STRING)<br />
		3 - Brush: Fill: see https://community.bistudio.com/wiki/setMarkerBrush (STRING)<br />
		4 - (OPTIONAL) Color: "ColorRed", "ColorBlue" etc. (STRING)<br />
		5 - (OPTIONAL) Size: an array with the width and the height, 1 being the default. (ARRAY)<br />
		6 - (OPTIONAL) Direction in degrees. (NUMBER)<br />
		7 - (OPTIONAL) Opacity, from 0 to 1. (NUMBER)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Object of the marker created. (MARKER)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>_mynewMarker = ["global", (getPos player), "RECTANGLE", "Solid", "ColorBlue", [250,250], 0, 0.5] call BRM_FMK_fnc_newMarkerArea;

_mynewMarker = ["local", (getPos player), "ELLIPSE", "Cross", "ColorRed", [250,250], 0, 0.5] call BRM_FMK_fnc_newMarkerArea;</code></pre></td></tr>
</table>

***

### newMarkerIcon
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_newMarkerIcon.sqf">BRM_FMK_fnc_newMarkerIcon</a></td></tr>
	<tr><td colspan="2">Easier and shorter way to create markers. Makes an icon marker.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Locality - "global" or "local" (STRING)<br />
		1 - Position. (ARRAY)<br />
		2 - Type: The marker's icon. See https://community.bistudio.com/wiki/cfgMarkers (STRING)<br />
		3 - (OPTIONAL) Color: "ColorRed", "ColorBlue" etc. (STRING)<br />
		4 - (OPTIONAL) Text. (STRING)<br />
		5 - (OPTIONAL) Size: an array with the width and the height, 1 being the default. (ARRAY)<br />
		6 - (OPTIONAL) Direction in degrees. (NUMBER)<br />
		7 - (OPTIONAL) Opacity, from 0 to 1. (NUMBER)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Object of the marker created. (MARKER)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>_mynewMarker = ["global", (getPos player), "hd_flag", "ColorBlue", "Help us!", [1,1], 0, 1] call BRM_FMK_fnc_newMarkerIcon;

_mynewMarker = ["local", (getPos enemy), "hd_warning", "ColorRed", "Enemy infantry", [0.5,0.5], 0, 0.3] call BRM_FMK_fnc_newMarkerIcon;</code></pre></td></tr>
</table>

***

### playGlobal
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_playGlobal.sqf">BRM_FMK_fnc_playGlobal</a></td></tr>
	<tr><td colspan="2">Plays a track global to all players.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Track. (STRING)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["LeadTrack01_F"] call BRM_FMK_fnc_playGlobal;</code></pre></td></tr>
</table>

***

### setGear
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_setGear.sqf">BRM_FMK_fnc_setGear</a> - <strong>DEPRECATED</strong>: Use <a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/wiki/API-Functions#setUnitLoadout">setUnitLoadout</a>.</td></tr>
	<tr><td colspan="2">Restores previously saved gear</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - A player object. (OBJECT)<br />
		1 - An array containing all gear. (ARRAY)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player, [player] call BRM_FMK_fnc_getGear] call BRM_FMK_fnc_setGear;</code></pre></td></tr>
</table>

***

### showText
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_showText.sqf">BRM_FMK_fnc_showText</a></td></tr>
	<tr><td colspan="2">Shows text in an organized and timed fashion.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		n Screens to display (ARRAY):<br />
			0 - Text to show (STRING)<br />
			1 - Type of title (STRING)<br />
			2 - How long to display (NUMBER)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>All titles have been displayed. (BOOLEAN)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[
	["This is an intro...", "BLACK FADED", 3],
	["And it just ended!", "PLAIN", 5]
] spawn BRM_FMK_fnc_showText;</code></pre></td></tr>
</table>

***

### stripItems
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_stripItems.sqf">BRM_FMK_fnc_stripItems</a></td></tr>
	<tr><td colspan="2">Remove all items from a unit object.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Unit (OBJECT)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player] call BRM_FMK_fnc_stripItems;</code></pre></td></tr>
</table>

***

### teamsExist
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_teamsExist.sqf">BRM_FMK_fnc_teamsExist</a></td></tr>
	<tr><td colspan="2">Loops through to see how many sub-teams exist under your squad.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Your side + squad. (STRING)<br />
		1 - Your own team. (NUMBER)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Sub-teams that exist in your squad, disregarding the Actual team.</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["blu_0", 1] call BRM_FMK_fnc_teamsExist;</code></pre></td></tr>
</table>

***

### unitFromName
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_unitFromName.sqf">BRM_FMK_fnc_unitFromName</a></td></tr>
	<tr><td colspan="2">Gets a unit's object from its name.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Name (STRING)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Unit (OBJECT)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>["Nife"] call BRM_FMK_fnc_unitFromName;</code></pre></td></tr>
</table>

***

### verboseArray
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_verboseArray.sqf">BRM_FMK_fnc_verboseArray</a></td></tr>
	<tr><td colspan="2">Converts an array into an english reading format.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - Array (ARRAY)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Verbosed array (STRING)</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>_myReadArray = [["Nife","Royal","Knite"]] call BRM_FMK_fnc_verboseArray; // "Nife, Royal and Knite"</code></pre></td></tr>
</table>

***

### weaponAway
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/engine/api/fn_weaponAway.sqf">BRM_FMK_fnc_weaponAway</a></td></tr>
	<tr><td colspan="2">The unit will put its current weapon away.</td></tr>
	<tr><td><strong>PARAMETERS</strong></td><td>
		0 - What unit should put the current weapon on back? (OBJECT)
	</td></tr>
	<tr><td><strong>RETURNS</strong></td><td>Nothing.</td></tr>
	<tr><td><strong>USAGE</strong></td><td><pre lang="sqf"><code>[player] call BRM_FMK_fnc_weaponAway;</code></pre></td></tr>
</table>
