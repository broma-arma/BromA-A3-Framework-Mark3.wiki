As with most games, ArmA has several events that are triggered according to what goes within the mission. The Framework saves you some work, and includes a few of those in already assigned scripts which you can easily edited.

If you're new to Event Handlers, [read this page in the BI Wiki](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers).

***

### init
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/custom-scripts/init.sqf">mission/custom-scripts/init.sqf</a></td></tr>
	<tr><td colspan="2">This script will be run for both the server and players.</td></tr>
	<tr><td><strong>Default</strong></td><td>Nothing.</td></tr>
</table>

***

### initPlayer
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/custom-scripts/initPlayer.sqf">mission/custom-scripts/initPlayer.sqf</a></td></tr>
	<tr><td colspan="2">This script will be run only for the Players.</td></tr>
	<tr><td><strong>Default</strong></td><td>Nothing.</td></tr>
</table>

***

### initServer
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/custom-scripts/initServer.sqf">mission/custom-scripts/initServer.sqf</a></td></tr>
	<tr><td colspan="2">This script will be run only for the Server.</td></tr>
	<tr><td><strong>Default</strong></td><td>Nothing.</td></tr>
</table>

***

### onAIKilled
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/framework/engine/events/fn_onAIKilled.sqf">framework/engine/events/fn_onAIKilled.sqf</a></td></tr>
	<tr><td colspan="2">Executes whenever an AI unit is killed.</td></tr>
	<tr><td><strong>Default</strong></td><td>Spawns script for body removal and adds a point to the killing side.</td></tr>
</table>

***

### initAI
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/framework/engine/events/fn_initAI.sqf">framework/engine/events/fn_initAI.sqf</a></td></tr>
	<tr><td colspan="2">Initializes all relevant scripts to AI spawned.</td></tr>
	<tr><td><strong>Default</strong></td><td>Assigns the proper mission gear.<br />
Adds Event Handlers.<br />
Assigns civilian casualties.<br />
Assigns the unit as "loaded".</td></tr>
</table>

***

### initPlayer
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/framework/engine/events/fn_initPlayer.sqf">framework/engine/events/fn_initPlayer.sqf</a></td></tr>
	<tr><td colspan="2">Initializes all relevant scripts to players who join the mission.</td></tr>
	<tr><td><strong>Default</strong></td><td>Logs players joining.<br />
Assigns JIP status.<br />
Removes unwanted JIPs.<br />
Synchronizes Time with the server.<br />
Removes spectators.<br />
Assigns Loadout.<br />
Initializes relevant variables.<br />
Adds Event Handlers.<br />
Changes the player unit's color.<br />
Assigns the unit as "loaded".</td></tr>
</table>

***

### initSpectator
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/framework/engine/events/fn_initSpectator.sqf">framework/engine/events/fn_initSpectator.sqf</a></td></tr>
	<tr><td colspan="2">Initializes all units who slot as Spectators.</td></tr>
	<tr><td><strong>Default</strong></td><td>Initializes the relevant spectator mode of preference.</td></tr>
</table>

***

### onPlayerKilled
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/framework/engine/events/fn_onPlayerKilled.sqf">framework/engine/events/fn_onPlayerKilled.sqf</a></td></tr>
	<tr><td colspan="2">Executes whenever a player unit is killed.</td></tr>
	<tr><td><strong>Default</strong></td><td>Adds a point to the killing side.</td></tr>
</table>

***

### onPlayerRespawn
<table>
	<tr><td colspan="2"><a href="https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/framework/engine/events/fn_onPlayerRespawn.sqf">framework/engine/events/fn_onPlayerRespawn.sqf</a></td></tr>
	<tr><td colspan="2">Executes whenever a player respawns.</td></tr>
	<tr><td><strong>Default</strong></td><td>Nothing.</td></tr>
</table>
