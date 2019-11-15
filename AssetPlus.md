[AssetPlus](https://github.com/mistername/AssetPlus) provides 3 interfaces:
1. [Fonts](https://github.com/risk-of-thunder/R2API/wiki/AssetPlus#fonts)
2. [Languages](https://github.com/risk-of-thunder/R2API/wiki/AssetPlus#languages)
3. [SoundBanks](https://github.com/risk-of-thunder/R2API/wiki/AssetPlus#soundBanks)

Each of these interfaces automatically add files from the appropriate type into the game, and have an `Add(string path)` method to load new files in. Soundbanks and Fonts may also be loaded as bytearrays.

## Fonts
By default all `*.font` files are loaded as fonts, provided they are TextMeshPro fonts. A conversion guide exists [here](https://forum.unity.com/threads/use-other-fonts-in-textmesh-pro.527960/)

Only the first font added by any mod will be loaded.

Alternatively, you can add a font by using `R2API.AssetPlus.Fonts.Add(TMPro.TMP_FontAsset)` object.

## Languages
By default all `*.language` files are loaded as language. They take the form of json files, like:
```json
{
    "strings": {
        "TOKEN1" : "value1",
        "TOKEN2" : "value2"
    }    
}
```
These follow the same format as the vanilla tokens found in `\Risk of Rain 2_Data\Language`. You can replace `strings` with languages like `en`/`de` to restrict these tokens to specific languages.

Alternatively you can add specific tokens with `R2API.AssetPlus.Languages.Add(string token, string value, string language = RoR2.Language.currentLanguage)`.

Some vanilla strings have format arguments like `{0}` overwriting these with strings that have no format arguments does not create errors.

### Example
```csharp
[R2APISubmoduleDependency("AssetPlus")]
class LanguageExample : BaseUnityPlugin
{
    private void Awake(){
        R2API.AssetPlus.Languages.Add("TITLE_SINGLEPLAYER","TOP TEXT");
        R2API.AssetPlus.Languages.Add("TITLE_EXIT","BoTtOm TeXt");
    }
}
```
 
## SoundBanks
By default all `*.sound` files are loaded as sounds,  provided they are WWise 2018.1 soundbanks.
Sounds exported by WWise get an eventid, and if you are manually adding a sound, you get this same eventid returned to you.

You can also unload soundbanks by using `R2API.AssetPlus.SoundBanks.Remove(uint eventid);`

[Example](https://github.com/mistername/RiskOfRainModding/blob/master/SoundPlusExamples/SoundPlusExampleEmbedded/SoundPlusExample.cs)
