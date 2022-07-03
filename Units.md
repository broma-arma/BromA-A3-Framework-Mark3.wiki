## Introduction

Units are one of the most important part of the Mission - after all, without them, there is no way to play. Although the Framework has already configured the default units to work from the get-go without the need of any further customization, doing so is incredibly easy and intuitive, as we will outline next.

## Parameters

Open the mission on the editor and open any given playable unit (_noted by a circle around their icon_), and edit its parameters.

### Name

Generally speaking, you shouldn't mess with an already existing Unit's name, as they fit into their team and that's important for its consistency. Units are named after the standard:

    "blu_7_0_1"

Let's pick that apart. Every bit between an underscore has a significance.

* The Unit's side. "blu", "op", "ind" and "civ" are valid.
* Unit's group, 0 being Command. Refer to the [Mission Settings](https://github.com/broma-arma/BromA-A3-Framework-Mark3/wiki/Mission-Settings#player-information) for more on that.
* The Unit's group element. 0 means the group is the "main" or "actual" one, then followed as normal.
* The Unit's own position within the group.

Some examples:

_Bravo Actual_:

    "blu_2_0_1"

_Alpha 1'3_:

    "blu_1_1_3"

_Godfather '2_

    "op_0_1_2"

### Init Line

The Unit's initialization line will usually be used to assign some important details about the Unit itself. However unlike the Unit's name, the mission maker is encouraged to make whatever changes are deemed relevant. Let's go over them.

    this setVariable ["unitInit",["red","USMC","rifleman","Alpha 2"], true];

As you can see, some arguments are being used.

* _"red"_ refers to the color of the unit.
* _"USMC"_ is the loadout used by it, if a custom one is needed.
* _"rifeman"_ determines the loadout role.
* _"Alpha 2"_ then forces the Unit's group name dynamically, but be careful not to name units in the same group with different names.

**Important! If you can't be bothered to change each individual attribute, using "*" will set them to use the default settings for the unit, which in 99% of the cases will work just fine.**


    this setVariable ["unitInit",["red","*","*","*"], true];

_Works like a charm._
