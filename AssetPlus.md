AssetPlus provides 3 interfaces:
1. Fonts
2. Languages
3. SoundBanks

Each of these interfaces automatically add files from the appropriate type into the game, and have an `Add(string path)` method to load new files in. Soundbanks and Fonts may also be loaded as bytearrays.

## Fonts
By default all `*.font` files are loaded as fonts, provided they are TextMeshPro fonts. A conversion guide exists [here](https://forum.unity.com/threads/use-other-fonts-in-textmesh-pro.527960/)

Only the first font added by any mod will be loaded.

Alternatively, you can add a font by using `R2API.AssetPlus.Fonts.Add(TMPro.TMP_FontAsset)` object.

## Languages** 
By default all `*.language` files are loaded as language.

###Example
```csharp
//in progress lmao
```
 
## SoundBanks
By default all `*.sound` files are loaded as sounds,  provided they are WWise 2018.1 soundbanks.
Sounds exported by WWise get an eventid, and if you are manually adding a sound, you get this same eventid returned to you.

You can also unload soundbanks by using `R2API.AssetPlus.SoundBanks.Remove(uint eventid);`

[Example](https://github.com/mistername/RiskOfRainModding/blob/master/SoundPlusExamples/SoundPlusExampleEmbedded/SoundPlusExample.cs)
