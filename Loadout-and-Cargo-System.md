

## Intro

In many missions, mission makers such as yourself will find it interesting to use equipment not generally issued alongside regular units, or even in some cases, want to make a completely new class. Usually in ArmA 3, such endeavors would require either lengthy Virtual Arsenal imports or third party mods; in the Framework, however, things are much simpler.

In this page, we will cover the ways users can change the default equipment in both units and containers such as vehicles or ammo boxes, easy and free of any headaches.

## Content

Memorizing classnames for both weapons and magazines has been for a while a pretty annoying and clumsy task, requiring at least some close reference such as a massive table or wiki. The Framework does away with that by introducing the concept of "content sheets", where relevant classnames are aliased into simpler versions.

Let's take a look.

As you can see, [conent_list.sqf](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/content/content-list.sqf) acts as a single file where all others are included.

Let's check out [vanilla_weapon_list.sqf](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/content/vanilla-weapon-list.sqf) and see what it looks like in practice.<br />
For example, `_100rnd65 = "100Rnd_65x39_caseless_mag";` assigns the classname for the "6.5 mm 100Rnd Mag" into the variable `_100rnd65` which may be easily remembered when making your loadout. Weapons work in a similar fashion, with `_AK74U = ["arifle_AKS_F",_30rnd545];` putting the value for the AK74U into a variable containing both the weapon and magazine classname.

These content sheets may be expanded at will, but for the most part they contain the majority of the most used content in the community, including RHS and ACE3.

## Loadouts

### Configuring

In the Framework's [mission/settings/mission-settings.sqf](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L33) file, the `side_a_faction`, `side_b_faction`, and `side_c_faction` specifies the loadout used by the side.

The available faction names can be found in the Addon's [loadouts/faction-list.sqf](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/faction-list.sqf), which also specifies the file that contains the faction's loadout. For example, the default `side_a_faction` is set to `"NATO"`. Checking the Addon's [faction-list.sqf](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/faction-list.sqf), we see that `"NATO"`'s loadout is in [`factions\nato.sqf`](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/factions/nato.sqf).

### Modify

If a faction doesn't quite fit your needs, the Framework allows making modifications to a faction's loadout.

As an example, let's say you want to use `"NATO"`, but want `_countRIFLE` to be `5`:
1. In the Framework's [mission/settings/mission-settings.sqf](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L66), add the faction to the `modified_loadouts` array.<br />For our example, we'll add `"NATO"`: `modified_loadouts = ["NATO"];`
2. Open the Framework's [mission/loadouts/mod-list.sqf](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/loadouts/mod-list.sqf) file.
3. Make a copy of the `case "TEMPLATE"` block and change `"TEMPLATE"` to the name of the faction.<br />For our example, it'd be `"NATO"`
4. Change the file name. The name doesn't matter, however it is best to name it after the faction.<br />For our example, we'll use `nato`.

[mission/loadouts/mod-list.sqf](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/loadouts/mod-list.sqf):
```sqf
switch(_factionID) do {
    case "TEMPLATE": {
        #include "factions\mods\template.sqf"
    };
    case "NATO": {
        #include "factions\mods\nato.sqf"
    };
};
```
5. Create the file in the Framework's [factions/mods](https://github.com/broma-arma/BromA-A3-Framework-Mark3/tree/master/mission/loadouts/factions/mods) directory and open it.<br />For our example, the file's name is `nato.sqf`
6. In the created file, you can make modifications to the loadout.<br />For our example, we'll put `_countRIFLE  = 5;` in it.

`factions/mods/nato.sqf`:
```sqf
_countRIFLE = 5;
```

### Custom

If none of the factions fit your needs, the Framework allows creating and using custom factions. If you do create a custom faction, it should be submitted to the [Addon](https://github.com/broma-arma/BromA-Framework-A3-Addon/).


read_local_loadouts_specific = [];
[https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L50](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L50)
read_local_cargo_specific = [];
[https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L51](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L51)
read_local_structure_specific = [];
[https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L55](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L55)
read_local_cargo = false;
[https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L59](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/settings/mission-settings.sqf#L59)

In order to utilize the loadout system included in the Framework, first we must create and then secondly link the _loadout sheet_ we want to utilize. Create your sheets in `mission\loadouts\factions\` and link them in [mission\loadouts\faction-list.sqf](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/loadouts/faction-list.sqf)

Let's take a look at the latter and understand how these are linked.

```sqf
case "CSAT": {
	#include "factions\csat.sqf"
};
```

As you can see, simply attribute a name to the loadout, and then `#include` the sheet within.


A template faction is included in the Framework: [mission/loadouts/factions/template.sqf](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/loadouts/factions/template.sqf)
Make a copy of it and rename it according to the faction your creating, preferably shortened. For instance, if your faction is "Private Military Contractor": `pmc.sqf`.

Clocking about 200 lines, at first the loadout sheets might appear to be bloated and cluttered, but consider how many classes and units are fully supported, with AGM, ACE3 and even vanilla medical systems integrated, hopefully you'll understand how truly efficient it really is.

Each sheet is divided into **7** parts:

1. **Faction Info** - determines details about the faction itself.
2. **Weapons** - weapons utilized by the faction.
3. **Ammo Count** - how much ammo will the faction have.
4. **Medical Supplies** - amount of meds the units and medics will have.
5. **Uniforms** - the dressing gear utilized by the faction.
8. **Vehicles** - vehicles of the faction, used by DAC and [Dynamic Vehicle Markers](#TODO)
9. **Objects** - objects used to create a DAC camp

#### Faction Info

Variable            | Description
-------------------:|------------
`_factionID`        | Shortened version of the faction's name, preferably the same as the filename uppercased. E.g. `"PMC"`
`_factionName`      | Name of the faction. E.g. `"Private Military Contractor"`
`_factionStructure` | ID of the [structure](#structures) that the faction uses.
`_factionCallsigns` | Array of group callsigns. Default options are [`_defaultCallsignBLUFOR`](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/4a562b658158321dc6b36c0916112ce89706c961/loadouts/includes/private-variables.sqf#L123), [`_defaultCallsignOPFOR`](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/4a562b658158321dc6b36c0916112ce89706c961/loadouts/includes/private-variables.sqf#L129), and [`_defaultCallsignINDFOR`](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/4a562b658158321dc6b36c0916112ce89706c961/loadouts/includes/private-variables.sqf#L135).
`_defaultSide`      | The faction's side alignment, important for radios and some other things.
`_defaultVoice`     | Voices spoken by the faction, supporting multiple. Check the available ones [here](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/content/broma-people-list.sqf).
`_defaultFace`      | Faces and skins in your faction. Check the available ones in [here](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/content/broma-people-list.sqf).
`_defaultName`      | Names. Check the available ones in [here](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/content/broma-people-list.sqf).
`_defaultInsignia`  | Which insignia or patch will the faction wear? Note: medics will by default wear the red cross patch.
`_defaultColor`     | The color of the faction. The color is a [CfgMarkerColors](https://community.bistudio.com/wiki/Arma_3:_CfgMarkerColors#Marker_Color_Classes) color, without the "Color" prefix. E.g. "red", "khaki", "green", etc.
`_factionSkill`     | Ignore, unused.

##### Weapons

`_commonX`<br />
A peculiarity of the Framework loadout system, this system allows you to determine weapons which will be shared across all other classes.<br />
For instance, simply setting `_commonRIFLE` to `_AK74` could change the rifle used by the Rifleman, RTO, Explosives Specialist, Medic, and potentially others to the AK-74.

_Note: Listed roles in the following may be inaccurate and can vary depending on the Faction's Structure._
Variable                  | Description
-------------------------:|------------
**Primary Weapon**        | 
`_commonRIFLE`            | Used by most roles.
`_commonRIFLEGL`          | Weapon with an underbarrel launcher, used by Grenadier and Team Leader.
`_reconRIFLE`             | Used by Recon roles.
`_commonAR`               | Used by Autorifleman.
`_commonMG`               | Used by Heavy Gunner.
`_commonMarksman`         | Used by Marksman, Recon Marksman, and Sharpshooter.
`_commonSniper`           | Used by Sniper.
`_commonSMG`              | Used by Helicopter Pilot, Helicopter Crew, and Crewman.
`_commonGL`               | Dedicated Grenade Launcher, used by Grenadier and Team Leader.
**Secondary Weapon**      | 
`_commonAT`               | Secondary weapon, Light Anti-Tank (LAT), commonly disposable, used by most roles.
`_specAT`                 | Secondary weapon, Medium Anti-Tank (MAT), used by Rifleman (AT) and Recon Scout (AT).
`_weaponsAA`              | Secondary weapon, used by Missile Specialist (AA).
`_weaponsAT`              | Secondary weapon, Heavy Anti-Tank (HAT), used by Missile Specialist (AT).
**Handgun**               | 
`_commonPistol`           | Used by Officer, Squad Leader, Team Leader, Recon Team Leader, and Pilot.
**Attachments**           | 
`_commonRCO`              | Rifle Combat Optic, commonly a medium range sight like an ACOG, used mostly by leading elements, but varies heavily per Structure.
`_commonCCO`              | Close Combat Optic, commonly a short range sight like a Red Dot, used mostly by leading elements, but varies heavily per Structure.
`_commonEOT`              | Same as `_commonCCO`, but used as an alternative CCO, like a Holographic, used in some Structures.
`_commonMAGNIFIED`        | Sight used by Sniper.
`_marksmanSCOPE`          | Sight used by Marksman.
`_specATSCOPE`            | Sight on the `_specAT` weapon.
`_commonSUPPRESSOR`       | Suppressor used by Recon roles.
`_commonPISTOLSUPPRESSOR` | Handgun Suppressor used by Recon Team Leader.
`_commonRAIL`             | Rail attachment used by most roles, only in "HIGH-TIER" or "US_STRUCTURE" Structure.
`_commonBIPOD`            | Bipod attachment used by most roles, only in "HIGH-TIER" or "US_STRUCTURE" Structure.
`_rifleSCOPE`             | Sight on the `_commonRIFLE` weapon, only in "HIGH-TIER" or "US_STRUCTURE" Structure.
`_mgSCOPE`                | Sight on the `_commonAR` weapon, only in "HIGH-TIER" or "US_STRUCTURE" Structure.
`_reconSCOPE`             | Sight used by Recon roles.

##### Ammo Count

Variable               | Description
----------------------:|------------
**_countX**            | Determines the amount of magazines for the relevant weapon.
`_countRifle`          | Also used for weapons that don't have a dedicated count variable, like `_reconRIFLE` or `_commonMARKSMAN`.
`_countRifleLOW`       | Same as `_countRifle`, but for units with low carry capacity, like medics, crewman, or weapon assistants.
`_countTracerRIFLE`    | Tracer magazines given to Squad Leader, Team Leader, Recon Team Leader, Rifleman, Autorifleman, Marksman, and Recon Marksman.
`_count40mm`           | 40mm count for the `_commonRIFLEGL` or `_commonGL`.
`_countPISTOL`         | 
`_countAR`             | 
`_countMG`             | 
`_countTracerMG`       | 
`_countSniper`         | 
`_countAT`             | 
`_countWeaponsAA`      | 
`_countWeaponsAT`      | 
`_countGRENADES`       | 
**_countXCARGO**       | How many magazines will be included in the faction's cargo supplies.
`_countRifleCARGO`     | 
`_count40mmCARGO`      | 
`_countPistolCARGO`    | 
`_countArCARGO`        | 
`_countMgCARGO`        | 
`_countSniperCARGO`    | 
`_countATCARGO`        | 
`_countSpecATCARGO`    | 
`_countWeaponsAACARGO` | 
`_countWeaponsATCARGO` | 
`_countGrenadesCARGO`  | 

##### Medical Supplies

Determines the amount of medical supplies the faction's medics and regular units will carry - should be entirely self-explanatory.

##### Uniforms

This section allows you to customize the uniforms and clothes worn by the units, divided by _HEAD_, _UNIFORM_, _VEST_, and _BACKPACK_. Same deal as before: for each class you may set it to be unique or just use it some other already defined value, like `_commonVEST`.

A very common pattern is to make an array with possible uniforms, and then select them randomly through `_randomHEAD = selectRandom _headsLIST;`, as seen in the [Mujahideen](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/factions/mujahideen.sqf) loadout.

Support for the HMG and tripods also included.

## Structures

Let's go over [mujahideen.sqf](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/factions/mujahideen.sqf).

Clocking about 200 lines, at first the loadout sheets might appear to be bloated and cluttered, but consider how many classes and units are fully supported, with AGM, ACE3 and even vanilla medical systems integrated, hopefully you'll understand how truly efficient it really is.

1. **Unit Loadout** - what will each individual unit class have.
2. **Misc** - maps, compass, NVGs, everything considered an essential.

**UNITS**

Each and every different unit has the potential to be customized like any other. Let's go over the individual functions to make sure you run into no trouble.

* **_useUniform** will add the designated HEAD, UNIFORM, VEST and BACKPACK to the unit.
* **_addToVest** / **_addToBackpack** / **_addToUniform** adds whatever designated item to the piece.
* **_addWeaponKit** gives the unit the desired weapon and the amount of rounds.
* **_attachToWeapon** attaches the designated equipment to either your "primary" or "secondary" weapon.
* **_addRadio** will add a radio to the unit. "BP" for a backpack radio, "LR" for a long-range, "SR" for a short-range. This function is both ACRE2 and TFAR compatible.
* **_linkItem** gives and links items such as maps, compass and other things with the unit.

**MISC**

Just the regular stuff: adds SR radios, maps, earplugs, etc.

## Cargo

### Configuring

Let's open [cargo-list.sqf](https://github.com/broma-arma/BromA-Framework-A3-Addon/blob/master/loadouts/cargo-list.sqf). From the get go, it's already kinda obvious what's going on: each case represents a different kind of loadout you can add to your cargo - such as "medical" and "ammo" - with different equipment and gear.

```sqf
[[_object,"magazine",
	[_bchemlight,25],
	[_rchemlight,25],
	[_gchemlight,25],
	[_wsmoke,25],
	[_rsmoke,25],
	[_gsmoke,25]
]] spawn BRM_FMK_fnc_addtoCargo;
```

Means, in this case, we'll be adding 25 of each chemlight and 25 of each smoke grenade. `_object` refers to our target container, and `"magazine"` denotes we're adding magazines, not `"weapon"` or `"item"` (this is important to note). Suppose we want to add Parachutes to an aircraft:

```sqf
case "parachutes": {
	[[_object,"backpack",
		[_parachute , 15]
	]] spawn BRM_FMK_fnc_addtoCargo;
};
```

Feel free to play around and add your own loadout cases as your mission demands.

### Usage

In order to use the cargo system, we'll be utilizing the function [BRM_fnc_assignCargo](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/loadouts/fn_assignCargo.sqf), with the following parameters:

1. The object where the cargo will go. `this` or `_myBox`
2. Faction the object belongs to. Apart from the faction name, `"opfor"`, `"blufor"`, etc. may also be utilized.
3. Array containing all cargo cases. `["ammo", "ammo_big"]`

In the end, we should have something like:

```sqf
[this, "opfor", ["ammo","medical","medical_adv"]] spawn BRM_fnc_assignCargo;
```

Look at the examples included in the default Framework scenario: they should give you a good idea on how it's done.

## In closing

This loadout system has been tried and tested for a loooooong time within this community, being met with a huge amount of success between its users. It goes without saying it still has ways to go, but we are confident you will certainly find ease when it comes to creating your own customized factions in order to add some extra realism to your missions.
