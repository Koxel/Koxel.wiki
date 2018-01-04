AssetInteractions are the possible actions on TileAssets, for example `Cut Down` or `Pick Up`.  
An AssetInteraction exists of a name, sprite and action sequence.  
  
#### Creating an AssetInteraction
1. Find your mod's folder (see [**Locating the Mods Folder**](https://github.com/Koxel/Koxel/wiki/Setting-up-your-environment#step-02-locating-the-mods-folder)).
2. If you haven't already, create a `AssetInteractions` folder to store all your AssetInteractions.
3. If you want you can create extra sub-folders, but this is not required.
4. Create a new JSON file called `YourAssetInteraction.json` (e.g. `CutDown.json`). This name does not actually matter.
5. Open this file in an editor.
6. Paste in the basic template for a AssetInteraction.  
```
{
    "Name": "New Name",
    "Sprite": "IconPath",
    "Sequence": []
}
```
7. Configure this to your wishes.

#### Configuring your AssetInteractions
- `Name`: This is the name of your AssetInteractions that will be used by the game.  
- `Sprite`: This is the path + name to the sprite you want to use. This works between mods: `Mod1/Sprites/SubFolder/CoolIcon.png` will be found by every mod by doing `SubFolder/CoolIcon.png`.
- `Sequence`: A list of [**AssetActions**](https://github.com/Koxel/Koxel/wiki/AssetActions) names. You can't make these Actions yourself, you can only use the predefined ones.

#### Note: you can leave out any attributes you don't want to configure and a default value will be used.

#### Example:
```
{
    "Name": "Cut Down",
    "Sprite": "Icons/Tools/Axe.png",
    "Sequence": ["DropItems", "DestroySelf"]
}
```

### Some Actions in your sequence require additional data per TileAsset. Make sure to check this in the [**AssetActions Reference**](https://github.com/Koxel/Koxel/wiki/AssetActions) and add required [**ActionData**](https://github.com/Koxel/Koxel/wiki/Adding-ActionData)!