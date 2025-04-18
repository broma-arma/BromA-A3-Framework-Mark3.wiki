To make use of AI Spawner, copy the [base config](#base-config) to `mission\objectives\ai_spawner.sqf`.

### Base Config
```sqf
[0, // config version, don't change
	[], // Spawner Settings
	[], // Waypoint Settings
	[], // Group Types
	[], // AI Skills
	[ // Spawners
		[ // Defend Spawner
			"defend", // type
			"Defend Spawner", // id
			side_b_side, // side
			"CSAT", // loadout
			"DEFAULT", // spawner settings
			zone_1, // zone trigger
			5, // delay each wave
			[ // Groups: [Group Type, Count, Waypoint Settings, Waypoint Count]
				["Squad", 2, "SAFE", 10],
				["LIGHT", 2, "SAFE", 5]
			],
			[[ // Camps: [position, group type, spawn count, spawn delay, distance to inactivate if players near]
				[camp_1, "Squad", 5, 5, 200]
			]],
			[ // conditions, 1- start  2- end
				{(true)},
				{(false)}
			]
		],
		[ // Attack Spawner
			"attack", // type
			"Attack Spawner", // id
			side_b_side, // side
			"CSAT", // loadout
			"DEFAULT", // spawner settings
			zone_1, // attack position
			5, // delay each wave
			[ // Groups, 1- Group Type, 2- count, 3- Waypoint Settings, 4- Waypoint Count
				["HEAVY", 3, "ATTACK"]
			],
			[
				[ // spawn positions
					"inf_spawn_1",
					"inf_spawn_2"
				]
			],
			[ // conditions, 1- start condition, 2- end condition
				{(true)},
				{(false)}
			],
			[{}, {}, {}, {}] // events 1 - start, 2 - end, 3 - each wave, 4 - waypoint on complete event
		],
		[ // Stalk Spawner
			"stalk", // type
			"Stalk Spawner", // id
			side_b_side, // side
			"CSAT", // loadout
			"DEFAULT", // spawner settings
			group player, // group to be stalked
			5, // delay each wave
			[ // Groups, [Group Type, Count, Waypoint Settings]
				["Team", 1, "ATTACK_NOLAMBS"]
			],
			[
				1500 // maximum distance where stalking group will be deleted if no player are around
			],
			[ // conditions, 1- start condition, 2- end condition
				{(true)},
				{(false)}
			],
			[{}, {}, {}, {}] // events 1 - start, 2 - end, 3 - each wave, 4 - waypoint on complete event
		]
	]
]
```

### Spawner Settings
A key/value pair of spawner settings, `["key", Settings]`.

Settings [ARRAY]

0. minimum distance from players to delete AI, when spawner is deleted. [NUMBER]<br />`-1` to never delete<br />`0` to instant delete
1. minimum distance from players to allow spawning [NUMBER]
2. disable LAMBS [BOOLEAN]
3. disable suppresion and autocombat and make ai keep moving charge position [BOOLEAN]
4. Unit cache distances [ARRAY/BOOLEAN]<br />`false` to disable caching

	0. Not in a vehicle [NUMBER/BOOLEAN]<br />`false` to disable caching
	1. In a vehicle [BOOLEAN]<br />`false` to disable caching
5. AI Skills setting [STRING]

#### Framework Settings
The framework includes the following settings:
```sqf
["DEFAULT", [100, 100, false, false, [500, 2000], "DEFAULT"]],
["ATTACK", [20, 100, false, true, false, "DEFAULT"]],
["ATTACK_NOLAMBS", [20, 100, true, true, false, "DEFAULT"]]
```

### Waypoint Settings
A key/value pair of waypoint settings, `["key", Settings]`.

Settings [ARRAY]

0. Radius. Default `0`. [NUMBER]
1. Search Radius (only for attack). Default `-1`, same as radius. [NUMBER]
2. Switches the unit behaviour when the waypoint becomes active. Default `"UNCHANGED"`. [STRING]<br />Options: `"UNCHANGED"`, `"CARELESS"`, `"SAFE"`, `"AWARE"`, `"COMBAT"`, `"STEALTH"`<br />Force the behavior of a waypoint, disables AUTOCOMBAT, by prefixing the behaviour with `"FORCE_"`, for example `"FORCE_COMBAT"`.
3. Changes a group's combat mode when the waypoint becomes active. Default `"NO CHANGE"`. [STRING]<br />Options: `"NO CHANGE"`, `"BLUE"`, `"GREEN"`, `"WHITE"`, `"YELLOW"`, `"RED"`.
4. Switches the group formation when the waypoint becomes active. Default `"NO CHANGE"`. [STRING]<br />Options: `"NO CHANGE"`, `"COLUMN"`, `"STAG COLUMN"`, `"WEDGE"`, `"ECH LEFT"`, `"ECH RIGHT"`, `"VEE"`, `"LINE"`, `"FILE"`, `"DIAMOND"`.
5. Switches the group speed mode when the waypoint becomes active. Default `"UNCHANGED"`. [STRING]<br />Options: `"UNCHANGED"`, `"LIMITED"`, `"NORMAL"`, `"FULL"`.
6. Statement expression executed when a waypoint is done. Default `""`. [STRING]
7. Defines the time between condition satisfaction and waypoint finish (randomly from min to max, with an average value mid). Default `[0, 0, 0]`. [ARRAY]

	0. Min [NUMBER]
	1. Mid [NUMBER]
	2. Max [NUMBER]
9. Completion radius of the waypoint (unit/vehicle's 'precision' will override if larger). Default `0`. [NUMBER]

#### Framework Settings
The framework includes the following settings:
```sqf
["DEFAULT", [25, 50, "SAFE", "YELLOW", "FILE", "LIMITED", "", [0, 0, 0]]],
["SAFE", [25, 50, "SAFE", "YELLOW", "FILE", "LIMITED", "", [0, 0, 0]]],
["AWARE", [50, 100, "AWARE", "RED", "WEDGE", "FULL", "", [0, 0, 0]]],
["DANGER", [50, 100, "COMBAT", "RED", "WEDGE", "FULL", "", [0, 0, 0]]]
```

### Group Types
A key/value pair of group types, `["key", Types]`.

Types [ARRAY]

0. Classname(s) of unit or vehicle [STRING/ARRAY]\
	`"%1"` will be replaced with `"B"`, `"O"`, `"I"`, or `"C"`, according to the spawner's side.\
	The following are replaced by the relevant faction vehicles: `"AA_VEHICLES"`, `"ATTACK_HELOS"`, `"ATTACK_PLANES"`, `"HEAVY_VEHICLES"`, `"LIGHT_VEHICLES"`, `"MEDIUM_VEHICLES"`, `"MOBILE_ARTILLERY"`, `"TRANSPORT_HELOS"`, `"TRANSPORT_PLANES"`, `"TRANSPORT_TRUCKS"`, `"STATIC_DEFENSE"`, `"BOATS"`, `"UAV"`, `"UGV"`, `"SUPPORT"`, `"SUBMARINES"`, `"MRAP_VEHICLES"`.\
	A random type can be specified by using a sub-array. For example, `["%1_Soldier_TL_F", ["%1_Soldier_LAT_F", "%1_Soldier_F", "%1_Soldier_AR_F"]]` would result in 2 men, one being a Team Leader and the other being a Light AT, Rifleman, or Autorifleman.

#### Framework Settings
The framework includes the following settings:
```sqf
["DEFAULT", ["%1_Soldier_TL_F", "%1_Soldier_AR_F", "%1_Soldier_LAT_F", "%1_Soldier_F"]],

["Squad", ["%1_Soldier_SL_F", "%1_medic_F", "%1_Soldier_F", "%1_soldier_M_F", "%1_Soldier_TL_F", "%1_Soldier_AR_F", "%1_Soldier_LAT_F", "%1_Soldier_F"]],
["Team", ["%1_Soldier_TL_F", "%1_Soldier_AR_F", "%1_Soldier_LAT_F", "%1_Soldier_F"]],
["Sentry", ["%1_Soldier_TL_F", ["%1_Soldier_LAT_F", "%1_Soldier_F", "%1_Soldier_F", "%1_Soldier_F"]]],

["TRUCK", ["TRANSPORT_TRUCKS"]],
["HELI", ["TRANSPORT_HELOS"]],
["PLANE", ["TRANSPORT_PLANES"]],
["BOAT", ["BOATS"]],
["SUPPORT", ["SUPPORT"]],

["LIGHT", ["LIGHT_VEHICLES"]],
["MEDIUM", ["MEDIUM_VEHICLES"]],
["HEAVY", ["HEAVY_VEHICLES"]],

["AA", ["AA_VEHICLES"]],
["AHELI", ["ATTACK_HELOS"]],
["APLANE", ["ATTACK_PLANES"]],
["ARTILLERY", ["MOBILE_ARTILLERY"]],
["STATIC", ["STATIC_DEFENSE"]],
["UAV", ["UAV"]],
["UGV", ["UGV"]],
["SUBMARINE", ["SUBMARINES"]],
["MRAP", ["MRAP_VEHICLES"]]
```

### AI Skills
A key/value pair of skills, `["key", skills]`.

Skills [ARRAY]\
&nbsp;&nbsp;&nbsp;&nbsp;0+. AI Skill [ARRAY]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. `"general"`, `"courage"`, `"aimingAccuracy"`, `"aimingShake"`, `"aimingSpeed"`, `"commanding"`, `"endurance"`, `"spotDistance"`, `"spotTime"`, or `"reloadSpeed"` [NUMBER]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. value in range 0 to 1 [NUMBER]

#### Framework Settings
The framework includes the following settings:
```sqf
["DEFAULT", [["general", 1], ["aimingAccuracy", 0.70], ["aimingShake", 0.75], ["aimingSpeed", 1], ["endurance", 1], ["spotDistance", 0.85], ["spotTime", 1], ["courage", 1], ["reloadSpeed", 1], ["commanding", 1]]]
```

### AI Spawners
Spawners [ARRAY]

0. Type of spawner to create: `"defend"`, `"attack"`, `"stalk"` [STRING]
1. Unique ID [STRING]
2. Side: `BLUFOR`, `OPFOR`, `INDEPENDENT`, `CIVILIAN` [SIDE]
3. Faction, E.g. `side_b_faction`, `"CSAT"`, `"NATO"`, ... [STRING]
4. [Spawner Settings](#spawner-settings) ID [STRING]
5. Target [OBJECT/GROUP/MARKER/LOCATION/POSITION/WAYPOINT/ARRAY]
6. Delay, in seconds, between waves [NUMBER]
7. Group configs [ARRAY]\
&nbsp;&nbsp;&nbsp;&nbsp;0+. Group config [ARRAY]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. [Type ID](#group-types) [STRING, defaults to `"DEFAULT"`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Count [NUMBER, defaults to `0`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. [Waypoint Settings ID](#waypoint-settings) [STRING, defaults to `"DEFAULT"`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. Waypoint count [NUMBER, defaults to `2`]
8. Type specific config [ARRAY, defaults to `[]`]\
&nbsp;&nbsp;&nbsp;&nbsp;defend:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. Camp configs [ARRAY, defaults to `[]`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0+. Camp config [ARRAY]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. position [TRIGGER]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. [group type](#group-types) [STRING]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. spawn count [NUMBER, defaults to `2`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. spawn delay [NUMBER, defaults to `5`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. distance to inactivate if players near [NUMBER, defaults to `200`]\
&nbsp;&nbsp;&nbsp;&nbsp;attack:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. Spawn positions [ARRAY, defaults to `[]`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0+. Spawn position [OBJECT/GROUP/MARKER/LOCATION/POSITION/WAYPOINT/ARRAY]\
&nbsp;&nbsp;&nbsp;&nbsp;stalk:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. maximum distance where stalking group will be deleted if no player are around [NUMBER, defaults to `_settingSafeSpawnDistance * 2`]
9. Conditions [ARRAY, defaults to `[]`]\
&nbsp;&nbsp;&nbsp;&nbsp;0. Start condition [CODE/NUMBER/ARRAY, defaults to `{ true }`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CODE: Condition for spawner to start\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NUMBER: Delay, in seconds, before spawner is started\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ARRAY:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. Condition for spawner to start [CODE, defaults to `{ true }`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Delay, in seconds, after condition returns true and before spawner is started [NUMBER, defaults to `0`]\
&nbsp;&nbsp;&nbsp;&nbsp;1. Condition for spawner to end [CODE/NUMBER/ARRAY, defaults to `{ false }`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CODE: Condition for spawner to end\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NUMBER: Group spawn limit\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ARRAY:\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;0. Condition for spawner to end [CODE, defaults to `{ false }`]\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Group spawn limit [NUMBER, defaults to `-1`]
10. Events [ARRAY, defaults to `[]`]\
&nbsp;&nbsp;&nbsp;&nbsp;0. Before a wave is spawned [CODE, defaults to `{}`]\
&nbsp;&nbsp;&nbsp;&nbsp;1. After a wave is spawned [CODE, defaults to `{}`]\
&nbsp;&nbsp;&nbsp;&nbsp;2. After a group is spawned [CODE, defaults to `{}`]\
&nbsp;&nbsp;&nbsp;&nbsp;3. After a group reaches a waypoint [CODE, defaults to `{}`]

### Full Example

```sqf
[0, // config version, don't change
	[ // Spawner Settings
		["EXAMPLE", [ // ID
			100, // minimum distance from players to delete AI, when spawner is deleted. -1 to never delete, 0 to instant delete (NUMBER)
			150, // minimum distance from players to allow spawning
			false, // disable LAMBS
			false, // disable suppresion and autocombat and make ai keep moving charge position
			[ // false to disable caching
				650, // infantry cache distance
				1000 // vehicle cache distance
			],
			"REGULAR" // AI Skills setting
		]]
	],

	[ // Waypoint Settings
		["EXAMPLE", [ // ID
			10, // Radius
			150, // Search Radius (only for attack)
			"SAFE", // Behaviour
			"YELLOW", // Combat Mode
			"FILE", // Formation
			"LIMITED", // Speed
			"", // Code
			[0, 0, 0] // Timeout [min, mid, max]
		]],
	],

	[ // Group Types
		// [ID, [Classname of units or array to choose random (for infantry use vanilla units)]]
		// "%1" is replaced with "B", "O", "I", or "C", according to spawner's side
		// The following are replaced by the vehicles in the faction: "AA_VEHICLES", "ATTACK_HELOS", "ATTACK_PLANES", "HEAVY_VEHICLES", "LIGHT_VEHICLES", "MEDIUM_VEHICLES", "MOBILE_ARTILLERY", "TRANSPORT_HELOS", "TRANSPORT_PLANES", "TRANSPORT_TRUCKS", "STATIC_DEFENSE", "BOATS", "UAV", "UGV", "SUPPORT", "SUBMARINES", "MRAP_VEHICLES"
		["EXAMPLE Infantry", ["%1_Soldier_TL_F", "%1_medic_F", ["%1_Soldier_F", "%1_Soldier_LAT_F"], ["%1_Soldier_AR_F", "%1_soldier_M_F"]]],
		["EXAMPLE Vehicles", ["O_MRAP_02_F", "O_G_Offroad_01_F", "O_Quadbike_01_F", "O_Truck_02_transport_F"]],
		["EXAMPLE Faction Vehicles", ["LIGHT_VEHICLES", "MEDIUM_VEHICLES", "HEAVY_VEHICLES"]]
	],

	[ // AI Skills
		["EXAMPLE Skills", [["general", 1], ["aimingAccuracy", 0.70], ["aimingShake", 0.75], ["aimingSpeed", 1], ["endurance", 1], ["spotDistance", 0.85], ["spotTime", 1], ["courage", 1], ["reloadSpeed", 1], ["commanding", 1]]]
	],

	[ // Spawners
		[ // Defend Spawner
			"defend", // type
			"Defend Spawner", // id
			side_b_side, // side
			"CSAT", // loadout
			"DEFAULT", // spawner settings
			zone_1, // zone trigger
			5, // delay each wave
			[ // Groups: [Group Type, Count, Waypoint Settings, Waypoint Count]
				["Infantry Team", 2, "SAFE", 10],
				["Cars", 2, "SAFE", 5]
			],
			[[ // Camps: [position, group type, spawn count, spawn delay, distance to inactivate if players near]
				[camp_1, "Infantry Team", 5, 5, 200]
			]],
			[ // conditions, 1- start  2- end
				{(true)},
				{(false)}
			]
		],
		[ // Attack Spawner
			"attack", // type
			"Attack Spawner", // id
			side_b_side, // side
			"CSAT", // loadout
			"DEFAULT", // spawner settings
			zone_1, // attack position
			5, // delay each wave
			[ // Groups, 1- Group Type, 2- count, 3- Waypoint Settings, 4- Waypoint Count
				["Tanks", 3, "AWARE"]
			],
			[
				[ // spawn positions
					"inf_spawn_1",
					"inf_spawn_2"
				]
			],
			[ // conditions, 1- start condition, 2- end condition
				{(true)},
				{(false)}
			],
			[{}, {}, {}, {}] // events 1 - start, 2 - end, 3 - each wave, 4 - waypoint on complete event
		],
		[ // Stalk Spawner
			"stalk", // type
			"Stalk Spawner", // id
			side_b_side, // side
			"CSAT", // loadout
			"DEFAULT", // spawner settings
			group player, // group to be stalked
			5, // delay each wave
			[ // Groups, [Group Type, Count, Waypoint Settings]
				["Infantry Team", 1, "AWARE"]
			],
			[
				1500 // maximum distance where stalking group will be deleted if no player are around
			],
			[ // conditions, 1- start condition, 2- end condition
				{(true)},
				{(false)}
			],
			[{}, {}, {}, {}] // events 1 - start, 2 - end, 3 - each wave, 4 - waypoint on complete event
		]
	]
]
```
