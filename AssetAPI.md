This submodule allows mods to add custom bodies to the body catalog.

It exposes one method `AddToBodyCatalog(GameObject, Texture2D)`. This adds your prefab to the bodycatalog with the specified icon. This allows the game to properly handle your body. In order to help facilitate access to your body, the index in the catalog is returned to you.

## Example
```csharp
[R2APISubmoduleDependency("AssetAPI")]
class bodyExample: BaseUnityPlugin
{
    //We can use your help!
}
```
Actual mods using this submodule: [Your mod here]()