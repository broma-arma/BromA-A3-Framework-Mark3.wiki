## Intro

In many missions, mission makers such as yourself will find it interesting to use equipment not generally issued alongside regular units, or even in some cases, want to make a completely new class. Usually in ArmA 3, such endeavors would require either lengthy Virtual Arsenal imports or third party mods; in the Framework, however, things are much simpler.

In this page, we will cover the ways users can change the default equipment in both units and containers such as vehicles or ammo boxes, easy and free of any headaches.

## Content

Memorizing classnames for both weapons and magazines has been for a while a pretty annoying and clumsy task, requiring at least some close reference such as a massive table or wiki. The Framework does away with that by introducing the concept of "content sheets", where relevant classnames are aliased into simpler versions.

Let's take a look.

    \mission\loadouts\content

As you can see, _conent_list_ acts as a single file where all others are included. Let's check out _vanilla_weapon_list.sqf_ and see what it looks like in practice.

For example, `_100rndM60 = "hlc_100Rnd_762x51_B_M60E4"` assigns the classname for the HLC M60 into the variable _100rndM60_ which may be easily remembered when making your loadout. Weapons work in a similar fashion, with `_AEK971 = ["hlc_rifle_aek971",_30rnd545]` putting the value for the AEK971 into a variable containing both the weapon and magazine classname.

These content sheets may be expanded at will, but for the most part they contain the majority of the most used content in the community, including RHS and ACE3.

## Cargo

### Configuring

Let's open `cargo-list.sqf`. From the get go, it's already kinda obvious what's going on: each case represents a different kind of loadout you can add to your cargo - such as "medical" and "ammo" - with different equipment and gear.

    [[_object,"magazine",
        [_bchemlight,25],
        [_rchemlight,25],
        [_gchemlight,25],
        [_wsmoke,25],
        [_rsmoke,25],
        [_gsmoke,25]
    ]] spawn _addtoCargo;

Means, in this case, we'll be adding 25 of each chemlight and 25 of each smoke grenade. _object refers to our target container, and _"magazine"_ denotes we're adding magazines, not _"weapons"_ or _"items"_ (this is important to note). Suppose we want to add Parachutes to an aircraft:

    case "parachutes": {
        [[_object,"backpack",
            [_parachute , 15]
        ]] spawn _addtoCargo;
    };

Feel free to play around and add your own loadout cases as your mission demands.

### Usage

In order to use the cargo system, we'll be utilizing the function _BRM_fnc_assignCargo_, with the following parameters:

1. The object where the cargo will go. _this_ or _myBox
2. Faction the object belongs to. Apart from the faction name, _"opfor"_, _"blufor", etc may also be utilized.
3. Array containing all cargo cases. _["ammo", "ammo_big"]_

In the end, we should have something like:

     [this, "opfor", ["ammo"","medical","medical_adv"]] spawn BRM_fnc_assignCargo

Look at the examples included in the default Framework scenario: they should give you a good idea on how it's done.

## Loadouts

### Configuring

In order to utilize the loadout system included in the Framework, first we must create and then secondly link the _loadout sheet_ we want to utilize. Create your sheets at:

    \mission\loadouts\factions

And link them at:
     
    \mission\loadouts\faction-list.sqf

Let's take a look at the former and understand how these are linked.

    case "CSAT": {
        #include "factions\csat.sqf"
    };

As you can see, simply attribute a name to the loadout, and then `#include` the sheet within.

### Editing a Loadout

Let's go over:

    \mission\loadouts\factions

And open `mujahideen.sqf`. Clocking about 350 lines, at first the loadout sheets might appear to be bloated and cluttered, but consider how many classes and units are fully supported, with AGM, ACE3 and even vanilla medical systems integrated, hopefully you'll understand how truly efficient it really is.

Each sheet is divided into **7** parts:

1. **Unit Info** - determines details about the faction itself.
2. **Weapons** - weapons utilized by the faction.
3. **Ammo Count** - how much ammo will the faction have.
4. **Medical Supplies** - amount of meds the units and medics will have.
5. **Uniforms** - the dressing gear utilized by the faction.
6. **Unit Loadout** - what will each individual unit class have.
7. **Misc** - maps, compass, NVs, everything considered an essential.

Let's cover each individual one.

***


**UNIT INFO**

* **_defaultSide** - The faction's side alignment, important for radios and some other things.
* **_defaultVoice** - Voices spoken by the faction, supporting multiple. Check the available ones at `broma-people-list.sqf` within your `content` folder.
* **_defaultFace** - Faces and skins in your faction. Check the available ones at `broma-people-list.sqf` within your `content` folder.
* **_defaultName** - Names. Check the available ones at `broma-people-list.sqf` within your `content` folder.
* **_defaultInsignia** - Which insignia or patch will the faction wear? Note: medics will by default wear the red cross patch.

**WEAPONS**

* **_commonRIFLE** / **_commonPISTOL** / **_commonMG** / **_commonX** - A peculiarity of the Framework loadout system, this system allows you to determine weapons which will be shared across all other classes.

> _Suppose in your loadout you have a Rifleman, an RTO, an Explosives Specialist, and a Medic. Usually, these classes just use a regular rifle, let's say an AKM. But what if we want to change that to a more modern AK-74? Instead of going through every single one of them, we can simply change their _commonRIFLE value to _AK74M and everything - ammo included - will fall in place._

* **_commonAT** - Anti-tank weapon carried by infantry.
* **_specAT** - Anti-tank weapon carried by specialists.
* **_commonRCO** / **_commonCCO** / **_commonSUPPRESSOR** - Weapon attachments.
* **_NVG** - Night Vision Goggles, may be left out empty.

**AMMO COUNT**

* **_countX** - Determines the amount of magazines for the determined weapon.
* **_countXLOW** - Same as above but for units with low carry capacity.
* **_countXCARGO** - How many magazines will be included in the faction's cargo supplies.

**MEDICAL SUPPLIES**

Determines the amount of medical supplies the faction's medics and regular units will carry - should be entirely self-explanatory.

**UNIFORMS**

This section allows you to customize the uniforms and clothes worn by the units, divided by _HEAD_, _UNIFORM_, _VEST_, and _BACKPACK_. Same deal as before: for each class you may set it to be unique or just use it some other already defined value, like _commonVEST

A very common pattern is to make an array with possible uniforms, and then select them randomly through `_randomHEAD = _headsLIST call BIS_fnc_selectRandom`, as seem in the Mujahideen loadout.

Support for the HMG and tripods also included.

**UNITS**

Each and every different unit has the potential to be customized like any other. Let's go over the individual functions to make sure you run into no trouble.

* _ _useUniform_ will add the designated HEAD, UNIFORM, VEST and BACKPACK to the unit.
* _ _addToVest / _addToBackpack / _addToUniform_ adds whatever designated item to the piece.
* _ _addWeaponKit_ gives the unit the desired weapon and the amount of rounds.
* _ _attachToWeapon_ attaches the designated equipment to either your "primary" or "secondary" weapon.
* _ _addRadio_ will add a radio to the unit. "BP" for a backpack radio, "LR" for a long-range, "SR" for a short-range. This function is both ACRE2 and TFAR compatible.
* _ _linkItem_ gives and links items such as maps, compass and other things with the unit.

**MISC**

Just the regular stuff: adds SR radios, maps, earplugs, etc.

## In closing

This loadout system has been tried and tested for a loooooong time within this community, being met with a huge amount of success between its users. It goes without saying it still has ways to go, but we are confident you will certainly find ease when it comes to creating your own customized factions in order to add some extra realism to your missions.