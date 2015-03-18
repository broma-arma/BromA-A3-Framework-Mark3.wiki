# Framework Plugins
Plugins are the backbone of the Framework, determining what features are added into the mission and how they are configured - and as such they behave in a fundamentally modular manner, configured to not only work out of the box with the rest of the Framework, but also simple to be disabled and removed should the mission maker call for it.

Here you have the common Plugins, included by default:

## AGM Compatibility

### Description:
This plugin is manages the creation of AGM related modules, such as respawning and the medical system, tied to the relevant parameters.
### Parameters:
Revive time - determines how long players will have to live after going unconscious.
### Functions:
    ================================================================================
    NAME: BRM_AGM_fnc_AGM_RevivePlayer
    AUTHOR(s): Nife
    DESCRIPTION: Revives a unit's AGM parameters.
    PARAMETERS:
        0 - Player (OBJECT)
    USAGE:
    [player] spawn BRM_AGM_fnc_AGM_RevivePlayer;
    RETURNS: Nothing.
    ================================================================================
### Settings:
	// Non-medic units can use epinephrine and blood bags.
	agm_settings_AllowNonmedics = true;

	// Unconcious units wake up by themselves after a while.
	agm_settings_AutomaticWakeup = true;

	// How much a unit bleeds, default 1.
	agm_settings_CoefBleeding = 1;

	// How much damage a unit takes, default 1.
	agm_settings_CoefDamage = 1;

	// How harder it is for non-medics to perform medical actions, default 1.
	agm_settings_CoefNonMedic = 4;

	// How much pain a unit feels, default 1.
	agm_settings_CoefPain = 1;

	// Player units who are unconcious will not die after being shot again.
	agm_settings_PreventDeathWhileUnconscious = true;

	// Player units won't die before going unconcious.
	agm_settings_PreventInstaDeath = true;

	// Require a diagnosis before treating a wounded unit.
	agm_settings_RequireDiagnosis = false;

	// Require only a single bandage to treat a unit.
	agm_settings_SingleBandage = false;

	// Disables screams of pain.
	agm_settings_DisableScreams = false;

## AO Limit
### Description:
Runs any code the mission maker wants whenever a player leaves the designated Area of Operations, denoted by a marker named "ao".
### Settings
    // Code that will be executed.
    left_ao_do = { hintSilent "Please remain within the Area of Operations." };