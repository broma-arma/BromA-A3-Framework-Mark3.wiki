As with most games, ArmA has several events that are triggered according to what goes within the mission. The Framework saves you some work, and includes a few of those in already assigned scripts which you can easily edited. Find them at:

    \framework\engine\events

If you're new to Event Handlers, [read this page in the BI Wiki](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers).

***

### fn_onAIKilled
**Description**: Executes whenever an AI unit is killed.<br/>
**Default**: Spawns script for body removal and adds a point to the killing side.

***

### fn_initAI
**Description**: Initializes all relevant scripts to AI spawned.<br/>
**Default:**<br/>
* Assigns the proper mission gear.
* Adds Event Handlers.
* Assigns civilian casualties.
* Assigns the unit as "loaded".

***

### fn_initPlayer
**Description**: Initializes all relevant scripts to players who join the mission.<br/>
**Default**:<br/>
* Logs players joining.
* Assigns JIP status.
* Removes unwanted JIPs.
* Synchronizes Time with the server.
* Removes spectators.
* Assigns Loadout.
* Initializes relevant variables.
* Adds Event Handlers.
* Changes the player unit's color.
* Assigns the unit as "loaded".

***

### fn_initSpectator
**Description**: Initializes all units who slot as Spectators.<br/>
**Default**: Initializes the relevant spectator mode of preference.<br/>

***

### fn_onPlayerKilled
**Description**: Executes whenever a player unit is killed.<br/>
**Default**: Adds a point to the killing side.<br/>

***

### fn_onPlayerRespawn
**Description**: Executes whenever a player respawns.<br/>
**Default**: Nothing.<br/>