Less of a Framework feature per-se, some of the relevant info about your mission may be easily configured here:

    mission\mission-info.sqf

I don't recommend messing with the entire file, so here's the relevant stuff:

* **@13: gameType** - Your mission's gamemode. [See this for reference](https://community.bistudio.com/wiki/Multiplayer_Game_Types).
* **@21: onLoadName** - The name of your mission (keep it brief).
* **@22: author** - Your name.
* **@23: onLoadMission** - A description about the mission, just some short introduction.
* **@24: loadScreen** - The loading screen image, don't change it here though.
* **@28: disableChannels** - Chat channels available in the mission.