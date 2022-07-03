Less of a Framework feature per-se, some of the relevant info about your mission may be easily configured in [mission\mission-info.sqf](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/mission-info.sqf).

I don't recommend messing with the entire file, so here's the relevant stuff:<br />
**@[13](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/mission-info.sqf#L13): gameType** - Your mission's gamemode. [See this for reference](https://community.bistudio.com/wiki/Multiplayer_Game_Types).<br />
**@[21](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/mission-info.sqf#L21): onLoadName** - The name of your mission (keep it brief).<br />
**@[22](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/mission-info.sqf#L22): author** - Your name.<br />
**@[23](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/mission-info.sqf#L23): onLoadMission** - A description about the mission, just some short introduction.<br />
**@[24](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/mission-info.sqf#L24): loadScreen** - The loading screen image, don't change it here though.<br />
**@[28](https://github.com/broma-arma/BromA-A3-Framework-Mark3/blob/master/mission/mission-info.sqf#L28): disableChannels** - Chat channels available in the mission.
