Sometimes in your missions, you'll want to do some scripting of your own, and that's okay. We've prepared some small functions to aid you in your endeavors.

Read and modify them at your own discretion:

    \framework\engine\functions\api

***

## fn_playGlobal.sqf

> NAME:
>     BRM_fnc_playGlobal
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Plays a track global to all players.

> PARAMETERS:
>     0 - Track. (STRING)
>     
> USAGE:
>     ["LeadTrack01_F"] call BRM_fnc_playGlobal
>     
> RETURNS:
>     Nothing.

***

## fn_weaponAway.sqf

> NAME:
>     BRM_fnc_weaponAway
>     
> AUTHOR(s):
>     commy2

> DESCRIPTION:
>     The unit will put its current weapon away.

> PARAMETERS:
>     0 - What unit should put the current weapon on back? (OBJECT)
>     
> USAGE:
>     [player] call BRM_fnc_weaponAway
>     
> RETURNS:
>     Nothing.

***

## fn_callCodeArea.sqf

> NAME:
>     BRM_fnc_callCodeArea
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Executes code on all units inside a trigger area. Call this from a trigger init field.
>     
> PARAMETERS:
>     0 - thisTrigger (TRIGGER)
>     1 - Filter (STRING that evaluates as an EXPRESSION)
>     2 - Code to be executed (STRING that evaluates as CODE)

> USAGE:
>     ON A TRIGGER'S INIT FIELD (make sure you set the condition to TRUE):
>     
>     _nul = [thisTrigger, "(side _x == east)", "[_x, 'side_b'] call BRM_fnc_initAI"] spawn BRM_fnc_callCodeArea
>     _nul = [thisTrigger, "(side _x == civilian) && (alive _x)", "[_x, 'RACS'] call BRM_fnc_initAI"] spawn BRM_fnc_callCodeArea
>     
> RETURNS:
>     All titles have been displayed. (BOOLEAN)

## fn_showText.sqf

> NAME:
>     BRM_fnc_showText
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Shows text in an organized and timed fashion.
>     
> PARAMETERS:
>     n Screens to display (ARRAY):
>         0 - Text to show (STRING)
>         1 - Type of title (STRING)
>         2 - How long to display (NUMBER)

> USAGE:
>     [
>         ["This is an intro...", "BLACK FADED", 3], 
>         ["And it just ended!", "PLAIN", 5]
>     ] spawn BRM_fnc_showText
>     
> RETURNS:
>     All titles have been displayed. (BOOLEAN)

***

## fn_stripItems.sqf

> NAME:
>     BRM_fnc_stripItems
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Remove all items from a unit object.

> PARAMETERS:
>     0 - Unit (OBJECT)
>     
> USAGE:
>     [player] call BRM_fnc_stripItems
>     
> RETURNS:
>     Nothing.

***

## fn_garrisonUnits.sqf

> NAME:
>     BRM_fnc_garrisonUnits
>     
> AUTHOR(s):
>     Zenophon  
>         Released under Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)
>         http://creativecommons.org/licenses/by-nc/4.0/

> DESCRIPTION:
>     Teleports the units to random windows of the building(s) within the distance
>     Faces units in the right direction and orders them to stand up or crouch on a roof
>     Units will only fill the building to as many positions as are at windows
>     Multiple buildings can be filled either evenly or to the limit of each sequentially

> PARAMETERS:
>     0 - The building(s) nearest this position is used (ARRAY)
>     1 - Array of objects, the units that will garrison the building(s) (ARRAY)
>     2 - Radius in which to fill building(s), -1 for only nearest building (SCALAR)
>     3 - true to put units on the roof, false for only inside (BOOLEAN)
>     4 - true to fill all buildings in radius evenly, false for one by one (BOOLEAN)
>     
> USAGE:
>     [getMarkerPos "myPosition", myArrayOfUnits, -1, true, true] call BRM_fnc_garrisonUnits
>     
> RETURNS:
>     Array of objects, the units that were not garrisoned (ARRAY)

***

## fn_newMarkerArea.sqf

> NAME:
>     BRM_fnc_newMarkerArea
>     
> AUTHOR(s):
>     Nife    

> DESCRIPTION:
>     Easier and shorter way to create markers. Makes an area marker.

> PARAMETERS:
>     0 - Locality - "global" or "local" (STRING)
>     1 - Position. (ARRAY)
>     2 - Type: The area type - "RECTANGLE" or "ELLIPSE" (STRING)
>     3 - Brush: Fill: see https://community.bistudio.com/wiki/setMarkerBrush (STRING)
>     4 - (OPTIONAL) Color: "ColorRed", "ColorBlue" etc. (STRING)
>     5 - (OPTIONAL) Size: an array with the width and the height, 1 being the default. (ARRAY)
>     6 - (OPTIONAL) Direction in degrees. (NUMBER)
>     7 - (OPTIONAL) Opacity, from 0 to 1. (NUMBER)
>     
> USAGE:
>     _mynewMarker = ["global", (getPos player), "RECTANGLE", "Solid", "ColorBlue", [250,250], 0, 0.5] call BRM_fnc_newMarkerArea
>     
>     _mynewMarker = ["local", (getPos player), "ELLIPSE", "Cross", "ColorRed", [250,250], 0, 0.5] call BRM_fnc_newMarkerArea
>     
> RETURNS:
>     Object of the marker created. (MARKER)

***

## fn_newMarkerIcon.sqf

> NAME:
>     BRM_fnc_newMarkerIcon

> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Easier and shorter way to create markers. Makes an icon marker.

> PARAMETERS:
>     0 - Locality - "global" or "local" (STRING)
>     1 - Position. (ARRAY)
>     2 - Type: The marker's icon. See https://community.bistudio.com/wiki/cfgMarkers (STRING)
>     3 - (OPTIONAL) Color: "ColorRed", "ColorBlue" etc. (STRING)
>     4 - (OPTIONAL) Text. (STRING)
>     5 - (OPTIONAL) Size: an array with the width and the height, 1 being the default. (ARRAY)
>     6 - (OPTIONAL) Direction in degrees. (NUMBER)
>     7 - (OPTIONAL) Opacity, from 0 to 1. (NUMBER)
>     
> USAGE:
>     _mynewMarker = ["global", (getPos player), "hd_flag", "ColorBlue", "Help us!", [1,1], 0, 1] call BRM_fnc_newMarkerIcon
>     
>     _mynewMarker = ["local", (getPos enemy), "hd_warning", "ColorRed", "Enemy infantry", [0.5,0.5], 0, 0.3] call BRM_fnc_newMarkerIcon    
>     
> RETURNS:
>     Object of the marker created. (MARKER)

***

## fn_verboseArray.sqf

> NAME:
>     BRM_fnc_verboseArray
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Converts an array into an english reading format.
>     
> PARAMETERS:
>     0 - Array (ARRAY)

> USAGE:
>     myReadArray = [["Nife","Royal","Knite"]] call BRM_fnc_colorToHex
>     >> "Nife, Royal and Knite"
>     
> RETURNS:
>     Verbosed array (STRING) 

***

## fn_colorToHex.sqf

> NAME:
>     BRM_fnc_colorToHex
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Converts a color name to its hexadecimal equivalent.
>     
> PARAMETERS:
>     0 - Color name (STRING)

> USAGE:
>     myColor = ["red"] call BRM_fnc_colorToHex
>     
> RETURNS:
>     Color hex code (STRING)

***

## fn_addIfNew.sqf

> NAME:
>     BRM_fnc_addIfNew
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Adds an item to an array if it doesn't currently exists in it - otherwise
>     replaces the current index.
>     
> PARAMETERS:
>     0 - Item to add (ANY)
>     1 - Array (ARRAY)

> USAGE:
>     ["Nife", myArrayOfPlayers] call BRM_fnc_addIfNew
>     
> RETURNS:
>     Index of the item.

***

## fn_unitFromName.sqf

> NAME:
>     BRM_fnc_unitFromName
>     
> AUTHOR(s):
>     Nife

> DESCRIPTION:
>     Gets a unit's object from its name.
>     
> PARAMETERS:
>     0 - Name (STRING)

> USAGE:
>     ["Nife"] call BRM_fnc_unitFromName
>     
> RETURNS:
>     Unit (OBJECT)

***

## fn_setGear.sqf

> Author: bux578

> Description:
> Restores previously saved gear

> Arguments:
> A player object, an array containing all gear

> Return value:
> An array containing all inventory items

***

## fn_getGear.sqf

> Author: bux578

> Description:
> Returns an array containing all items of a given unit

> Arguments:
> A player object

> Return value:
> An array containing all inventory items