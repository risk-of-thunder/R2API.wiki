R2API is designed to provide an abstraction layer in order to expose and simplify APIs to allow developers to modify Risk of Rain 2 more easily, while still keeping mod interoperability in mind.

## R2API SubModules:
Starting with the December Content Update for Risk of Rain 2, mods will need to explicitly request submodules to be loaded with the **`R2APISubmoduleDependency`  attribute**. 
These are loaded under the `R2API` namespace.
### CommandHelper
Currently located under `Utils.CommandHelper`, [CommandHelper](https://github.com/risk-of-thunder/R2API/wiki/CommandHelper) allows mods to initialize their convars and concommands.
### DifficultyAPI 
[DifficultyAPI](https://github.com/risk-of-thunder/R2API/wiki/DifficultyAPI) adds a unified way for difficulty mods to add themselves to the menu.
### InventoryAPI
[InventoryAPI](https://github.com/risk-of-thunder/R2API/wiki/InventoryAPI) 
### ItemAPI
[ItemAPI](https://github.com/risk-of-thunder/R2API/wiki/ItemAPI) adds a unified way to add items, equipment, buffs, and elites to the game.
### LoadoutAPI
[LoadoutAPI](https://github.com/risk-of-thunder/R2API/wiki/LoadoutAPI)
### LobbyConfigAPI
[LobbyConfigAPI](https://github.com/risk-of-thunder/R2API/wiki/LobbyConfigAPI) adds a unified way to add rules to the pregame lobby.

## R2API Utilities
These are generally located under `R2API.Utils` namespace.
###
**APISubmodule**
Class that handle the loading of the r2api submodules, mod makers should be aware of this class as you need to use the **`R2APISubmoduleDependency`  attribute**.
It also allow to check if a specific submodule is loaded (safety check for your mod)
### Notification
Currently located under `R2API` namespace, this class is for creating generic notifcations.
### ChatMessage
Eases up creating (colored) chat messages on mods.
### ManualLogSourceExtension 
After `using R2API.Utils`, this allows mods to generate block messages on their Logger provided by BepInEx.
### Reflection
After `using R2API.Utils`, this extends types and objects with cacheable reflection methods. See the Risk of Thunder Wiki.