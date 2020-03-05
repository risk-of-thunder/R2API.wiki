R2API is designed to provide an abstraction layer in order to expose and simplify APIs to allow developers to modify Risk of Rain 2 more easily, while still keeping mod interoperability in mind.

# Contents:
R2API provides 3 files, each with a different purpose:

## Assembly-CSharp.R2API.mm.dll
This is a MonoMod patch and is ran before any plugin is initialized
* It fixes certain behaviour in the `CatalogModHelper` class
* It prevents the game for searching non-game assemblies to prevent stuttering.
* It prevents certain methods from inlining so that they can be hooked.

## MMHOOK_Assembly-CSharp.dll
This assembly provides the On and IL hooks to R2API and other mods. 

## R2API.dll
R2API consists of two parts: it's submodules and it's utility functions. 

## R2API SubModules:
Starting with the December Content Update for Risk of Rain 2, mods will need to explicitly request submodules to be loaded with the **`R2APISubmoduleDependency`  attribute**. 
These are loaded under the `R2API` namespace.
### AssetAPI
[AssetAPI](https://github.com/risk-of-thunder/R2API/wiki/AssetAPI) provides a way to load assetbundles into the game. Often used in combination with *ResourcesAPI*
### AssetPlus
[AssetPlus](https://github.com/risk-of-thunder/R2API/wiki/AssetPlus) is an external project for loading language tokens/files, sounds and fonts. It's core repo may be found [here](https://github.com/mistername/AssetPlus/tree/master)
### CommandHelper
Currently located under `Utils.CommandHelper`, [CommandHelper](https://github.com/risk-of-thunder/R2API/wiki/CommandHelper) allows mods to initialize their convars and concommands.
### DifficultyAPI 
[DifficultyAPI](https://github.com/risk-of-thunder/R2API/wiki/DifficultyAPI) adds a unified way for difficulty mods to add themselves to the menu.
### EntityAPI
[EntityAPI](https://github.com/risk-of-thunder/R2API/wiki/EntityAPI)
### InventoryAPI
[InventoryAPI](https://github.com/risk-of-thunder/R2API/wiki/InventoryAPI) 
### ItemAPI
[ItemAPI](https://github.com/risk-of-thunder/R2API/wiki/ItemAPI) adds a unified way to add items, equipment, buffs, and elites to the game.
### ItemDropAPI
[ItemDropAPI](https://github.com/risk-of-thunder/R2API/wiki/ItemDropAPI) creates a way for custom items and equipment to drop, while also allowing modders to prevent certain pickups from dropping.
### LoadoutAPI
[LoadoutAPI](https://github.com/risk-of-thunder/R2API/wiki/LoadoutAPI)
### LobbyConfigAPI
[LobbyConfigAPI](https://github.com/risk-of-thunder/R2API/wiki/LobbyConfigAPI) adds a unified way to add rules to the pregame lobby.
### PlayerAPI
PlayerAPI is not a valid submodule at the time of writing. If it were, it'd provide an abstraction layer to the playerstats for an easier way of modifiying these.
### ResourcesAPI
[ResourcesAPI](https://github.com/risk-of-thunder/R2API/wiki/ResourcesAPI)
- Creates a detour for mods to load in their own resources/assets.
- Hooking on UnityEngine.Resources.Load is being done so that the paths provided are scanned, if an assetbundle path is recognized it'll instead load the asset directly from the assetbundle. This instead of hooking every place manually is much better.
- Custom path must follow a pattern like this :
When an assetbundle is added to the api, a modprefix must come with it, for example : `@MyAssetBundle`
The path to the custom object provided then looks like this : `@MyAssetBundle:Assets/Import/belt/belt.prefab`

### SurvivorAPI
[SurvivorAPI](https://github.com/risk-of-thunder/R2API/wiki/SurvivorAPI) adds a unified way to add additional survivors.
### SkinAPI
[SkinAPI](https://github.com/risk-of-thunder/R2API/wiki/SkinAPI) Helpers for adding skin related changes
### SkillAPI
[SkillAPI](https://github.com/risk-of-thunder/R2API/wiki/SkillAPI) Helpers for adding skills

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