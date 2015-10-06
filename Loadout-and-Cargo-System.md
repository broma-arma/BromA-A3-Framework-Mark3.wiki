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
2. Side the object belongs to (determines radios placed). _"opfor"_, _"blufor", etc.
3. Array containing all cargo cases. _["ammo", "ammo_big"]_

In the end, we should have something like:

     [this, "opfor", ["ammo"","medical","medical_adv"]] spawn BRM_fnc_assignCargo

Look at the examples included in the default Framework scenario: they should give you a good idea on how it's done.