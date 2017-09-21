## CaRpg uses Angelscript language, for syntax check [their manual](http://www.angelcode.com/angelscript/sdk/docs/manual/index.html). This document is WIP as scripting is not available yet for version 0.5.

**Member variables shouldn't be modified from script (unless there is written that they can be) because they won't have side effects (send to other players, update gui), use specific functions for that.**

# Helper
## Helper types
Int2 - 2d integer point

Vec2 - 2d float point

Vec3 - 3d float point

Vec4 - 4d float point

## Helper functions
void Info(const string& in) - log info message.

void Warn(const string& in) - log warning message.

void Error(const string& in) - log error message.

string Format(?in, ...) - format string C# like that takes position parameters, takes from 1 to 9 parameters (may increase in feature). Example: Format("{0}: {1}", C.player.name, C.player.level);

# Types
## Unit
In game unit, can be npc or player. Members:
- Player@ player - pointer to Player type, null for npc
- int gold - gold owned by unit
- Vec3 pos - in location position

## Player
Player specific data of unit. Members:
- Unit@ unit - pointer to Unit

# Script context
Script context is global property C, that contains various global instances.
- player - current player (in multiplayer means "me")

Example:
```
Info(C.player.name)
```
