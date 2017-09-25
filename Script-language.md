## CaRpg uses Angelscript language, for syntax check [their manual](http://www.angelcode.com/angelscript/sdk/docs/manual/index.html). This document is WIP as scripting is not available yet for version 0.5.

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

# Enums
CLASS - player/hero class.
- BARBARIAN
- BARD
- CLERIC
- DRUID
- HUNTER
- MAGE
- MONK
- PALADIN,
- ROGUE
- WARRIOR

HERO_MODE - Hero mode.
- HM_WANDER - wanders around town
- HM_WAIT - wait in place
- HM_FALLOW - fallow leader
- HM_LEAVE - leaving location

LOCATION_TYPE - world map location type.
- L_CITY
- L_CAVE
- L_CAMP
- L_DUNGEON
- L_CRYPT
- L_FOREST
- L_MOONWELL
- L_ENCOUNTER
- L_ACADEMY

# Types
## Item
Base item.

## Location
Location on world map.

Members:
- const string name
- const LOCATION_TYPE type

## HeroData
Recruit-able units specific data.

Members:
- const CLASS clas - hero class
- const int credit - gold need to pay to other team members
- const bool free - don't receive gold when in team
- bool know_name - player know this hero name (can't change from true to false)
- bool lost_pvp - true if unit lost pvp recently
- bool melee - true if hero prefer melee combat instead of ranged
- HERO_MODE mode - hero mode (fallow/wait/wander)
- const string name - hero name
- const bool team_member - true if is team member
- const Unit@ unit - unit pointer

## HumanData
Human specific data, hair color/type etc.

Members:
- const int beard - beard type or -1 if none
- const float height - unit height (1.0 +- 0.15), 1.0 = ~180 cm
- const int hair - hair type or -1 if none
- const Vec4 hair_color
- const int mustache - mustache type or -1 if none

## Player
Player specific data of unit.

Members:
- const CLASS clas - player class
- const int credit - gold need to pay to other team members
- const string name - hero name
- const Unit@ unit - pointer to Unit

## Unit
In game unit, can be npc or player.

Members:
- const int gold - gold owned by unit
- const HeroData@ hero - hero data (recruit-able units) or null
- const int level - unit level
- const Player@ player - pointer to Player type, null for npc
- const Vec3 pos - in location position

Methods:
- float GetHpp() - returns health percentage (0-1)
- uint GiveGold(Unit@ unit, uint gold) - give gold to other unit, return number of gold given

# Global objects
## Items
Global handling of items.

Methods:
- Item@ Get(const string& in id) - return item by id, throw if not found
- Item@ TryGet(const string& in id) - return item by id or null

## Script context
Script context is global property C, that contains various global instances.
- const Location@ location - current location
- const Unit@ talker - current dialog npc talker
- const Player@ player - current player in dialog or local_player
- const Player@ local_player - local player for this client

Example:
```
Info(C.player.name)
```

## Team
Global instance Team, representing player team. Active team members mean that the take share in gold, inactive are free.

Members:
- bool - allow_free_recruit - can recruit free first hero
- const bool - is_bandit - true if player should be attacked by citizens, can be changed

Methods:
- Unit@ GetActiveMember(uint index) - get active member by index
- uint GetActiveNpcCount() - return active npc count
- uint GetActiveTeamSize() - return active team size
- Unit@ GetLeader() - return current leader
- uint GetMaxSize() - return max team size (currently 8)
- uint GetNpcCount() - return npc count
- uint GetTeamSize() - get team size
- bool HaveActiveNpc() - return true if there is any active npc in team
- Unit@ GetMember(uint index) - get member by index
- bool HaveNpc() - return true if there is any npc in team
- bool HaveOtherActiveTeamMember() - return true if there is other active team member (besides local_player)
- bool HaveOtherPlayer() - return true if there is other player besides local_player
- bool IsAnyoneAlive() - return true if anyone is alive
- bool IsLeader(Unit@ unit) - return true if unit is leader
- bool IsTeamMember(Unit@ unit) - return true if unit is team member
