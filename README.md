# CustomRecipesAPI for Quest

CGNik's CustomRecipesAPI v14, built for the Quest client. Same public API as the PC DLL (81 of 81 public members match), so a mod written against CustomRecipesAPI compiles for Quest without touching its CustomRecipesAPI calls. It also keeps the two v10 members v13 dropped, so Quest mods built against 1.0.0 keep working.

Original: https://github.com/CG-Nik/CustomRecipesAPI

## Install

Headset: put `CustomRecipesAPI.dll` (this build) in the headset's Mods folder, next to the Quest builds of the mods that use it, or take it from the Download board:

```
/sdcard/Android/data/com.Alta.ATownshipTale/files/MelonLoader/com.Alta.ATownshipTale/Mods/
```

Server: CGNik's own PC `CustomRecipesAPI.dll` v14. Mods that set up a mould late, such as PotionBottleMould, need v14 there; others work on v13 too. A Quest is never a server, so this build is the player side only.

On its own it shows nothing new. It is what Quest versions of mods built on CustomRecipesAPI need, such as MetalHandleMoulds, CGNiksCustomResources and PotionBottleMould for Quest.

## What a player's game needs from it

- Custom moulds in the game's mould list. A mould made on the server reaches players as a number; without the definition the player's game can't show it.
- The mould's face drawn in its item set's material, for item sets given one in `itemSetCustomMaterials`.
- The wider filters on the mould presses, the ore docks and the Ore Pickup Dock, so the player's hand can put a newly mouldable or smeltable item in.
- Custom chisel shapes and their book pages.

Smelting recipes, ingots, item sets and the smelter run on the server. They are still set up here, as on a PC player.

## Differences from the PC DLL

| PC v14 | Quest build |
|---|---|
| Patches `SpawnHelper.Spawn` so smelted items spawn with the offsets in `smelterSpawnPositionOffsets` / `smelterSpawnRotationOffsets` | No patch: only a server smelts. The two dictionaries are kept and filled the same way |
| `VanillaOreAndIngotItems` is filled when the class loads | Filled at the start of setup, before `PreSetUpRecipes`. Read it from your setup handlers, not from `OnInitializeMelon` |
| A missing dock filter, tag or vanilla item throws and stops setup | It logs an error naming what is missing and setup goes on |
| Finds a dock filter among what the game has loaded | The Quest loads a structure only when one is near, so the mould press or smelter that owns a filter is loaded first, once, and only when there is something to add to it |
| The `Mould.SetDefinition` postfix throws for a mould whose item set has no custom material | Such moulds keep their own look |
| `SetUpMould` has eight parameters | The same, and the seven parameter one from v10 and `AddMouldItemComponent` are kept for mods built against 1.0.0 |
| Setup at `OnLateInitializeMelon` | The same, and at frame 300 if LemonLoader never calls it |
| `new` and reflection for game objects | Copies of the game's own objects and IL2CPP properties: no game type is built with `new` |

## Porting a mod that uses it

Your calls stay as they are. What changes is what changes for any Quest port:

- Reference this DLL and the LemonLoader IL2CPP assemblies, `MelonGame("Alta", "Att_Quest")`.
- `HashedGeneralValue<Item>.All` is an IL2CPP enumerable, so LINQ's `Where` doesn't compile against it: look items up by hash in `HashedGeneralValue<Item>.items` after `CheckItems()`.
- PC asset bundles don't load on Android, and Quest has no `AssetBundle.LoadFromStream`. Build the bundle for Android and load it from a file.

## Building

`build.ps1` builds `quest\CustomRecipesAPI.Quest.csproj` into `build\`. Put LemonLoader's `net8` folder and its generated `Il2CppAssemblies` in `lemon\`.

## Credits

CustomRecipesAPI is by CGNik, under the MIT licence. Quest port by Shadow.

This is an unofficial, fan made mod for A Township Tale. It is not affiliated with or endorsed by the owners or developers of A Township Tale.
