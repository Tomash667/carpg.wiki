## CaRpg uses Angelscript language, for syntax check [their manual](http://www.angelcode.com/angelscript/sdk/docs/manual/index.html). This document is WIP as scripting is not available yet for version 0.5.

**Member variables shouldn't be modified from script (unless there is written that they can be) because they won't have side effects (send to other players, update gui), use specific functions for that.**

# Helper
## Helper types
- Int2 - 2d integer point
- Vec2 - 2d float point
- Vec3 - 3d float point
- Vec4 - 4d float point

## Helper functions
- void Info(const string& in) - log info message.
- void Warn(const string& in) - log warning message.
- void Error(const string& in) - log error message.
- string Format(?in, ...) - format string C# like that takes position parameters, takes from 1 to 9 parameters (may increase in feature). Example: Format("{0}: {1}", C.player.name, C.player.level);

# Types
## Location
Location on world map.

Types LOCATION_TYPE:
- L_CITY
- L_CAVE
- L_CAMP
- L_DUNGEON
- L_CRYPT
- L_FOREST
- L_MOONWELL
- L_ENCOUNTER
- L_ACADEMY

Members:
- LOCATION_TYPE type

## HeroData
Recruit-able units specific data.

Members:
- bool lost_pvp - true if unit lost pvp recently

## Player
Player specific data of unit. Members:
- Unit@ unit - pointer to Unit

## Team
Global instance representing player team. Active team members mean that the take share in gold, inactive are free.

Members:
- bool - is_bandit - true if player should be attacked by citizens, can be changed

Methods:
- uint GetActiveNpcCount() - return active npc count
- uint GetActiveTeamSize() - return active team size
- Unit@ GetLeader() - return current leader
- uint GetMaxSize() - return max team size (currently 8)
- uint GetNpcCount() - return npc count
- uint GetTeamSize() - get team size
- bool HaveActiveNpc() - return true if there is any active npc in team
- bool HaveNpc() - return true if there is any npc in team
- bool HaveOtherActiveTeamMember() - return true if there is other active team member (besides local_player)
- bool HaveOtherPlayer() - return true if there is other player besides local_player
- bool IsAnyoneAlive() - return true if anyone is alive
- bool IsLeader(Unit@ unit) - return true if unit is leader
- bool IsTeamMember(Unit@ unit) - return true if unit is team member

## Unit
In game unit, can be npc or player.

Members:
- Player@ player - pointer to Player type, null for npc
- HeroData@ hero - hero data (recruit-able units) or null
- int gold - gold owned by unit
- Vec3 pos - in location position

Methods:
- float GetHpp() - returns health percentage (0-1)

# Script context
Script context is global property C, that contains various global instances.
- Location@ location - current location
- Unit@ talker - current dialog npc talker
- Player@ player - current player in dialog or local_player
- Player@ local_player - local player for this client

Example:
```
Info(C.player.name)
```
