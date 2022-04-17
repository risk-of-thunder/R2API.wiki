# Use ContentAddition
The following `LoadoutAPI` methods are obsoleted and should instead use the `ContentAddition` submodule under it.
 * `public static bool AddSkill(Type? t)`
   * please add your SkillTypes via `R2API.ContentManagement.ContentAdditionHelpers.AddEntityState<T>()`
 * `SerializableEntityStateType StateTypeOf<T>()`
   * please add your SkillTypes via `R2API.ContentManagement.ContentAdditionHelpers.AddEntityState<T>()`
 * `public static bool AddSkillDef(SkillDef? s)`
   * please add your SkillDefs via `R2API.ContentManagement.ContentAdditionHelpers.AddSkillDef()`
 * `public static bool AddSkillFamily(SkillFamily? sf)`
   * please add your SkillFamilies via `R2API.ContentManagement.ContentAdditionHelpers.AddSkillFamily()`

## [LoadoutAPI](https://github.com/risk-of-thunder/R2API/blob/master/R2API/LoadoutAPI.cs)
## Skins
### CreateSkinIcon
This method generates a skill icon styled after the in-game ones. <img src="https://static.wikia.nocookie.net/riskofrain2_gamepedia_en/images/8/8d/Default_Huntress.png/revision/latest/scale-to-width-down/128?cb=20200318085756" alt="Huntress Default Skin Icon" width=25/>

### SkinDefInfo
        /// A container struct for all SkinDef parameters.
        /// Use this to set skinDef values, then call CreateNewSkinDef().

### CreateNewSkinDef
        /// Creates a new SkinDef from a SkinDefInfo.
        /// Note that this prevents null-refs by disabling SkinDef awake while the SkinDef is being created.
        /// The things that occur during awake are performed when first applied to a character instead.

### AddSkinToCharacter
        /// Adds a skin to the body prefab for a character.
        /// Will attempt to create a default skin if one is not present.
        /// Must be called during plugin Awake or OnEnable. If called afterwards the new skins must be added to bodycatalog manually.

