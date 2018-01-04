For this guide I expect you to already have a mod setup in the game ([**Modding Guide**](https://github.com/Koxel/Koxel/wiki/Modding-Guide)).  
Adding a TileAsset is really easy and only requires a few files.  
If you're looking to add your own models as well, see [**Adding Models**](https://github.com/Koxel/Koxel/wiki/Adding-Models).  
In this guide we'll only be focusing on creating a tree with custom properties, it will look the exact same as the normal one.

1. Find your mod's folder (see [**Locating the Mods Folder**](https://github.com/Koxel/Koxel/wiki/Setting-up-your-environment#step-02-locating-the-mods-folder)).
2. If you haven't already, create a `TileAssets` folder to store all your TileAssets.
3. Create a new folder called `YourTileAsset` (e.g. `SmallTree`), this is not required but it's good to have everything organised. 
4. Create a file called `YourTileAsset.asset.json` (e.g. `SmallTree.asset.json`). Again, the name doesn't actually matter, as long as it ends with `.asset.json`.
5. Open this file in an editor.
6. Paste in the basic template for a TileAsset.  
```
{
    "Name": "New Asset",
    "Model": "ModelName",
    "SpawnChance": 1,
    "SizeRange": [0.2, 0.5],
    "Interactions": []
}
```
7. Configure this to your wishes.

#### Configuring your TileAsset
- `Name`: This is the name of your TileAsset that will be used by the game.  
- `Model`: This is the name of the model you want to use. This *has* to be the exact same as the model's file name (without file extension).
- `SpawnChance`: Just play around with the value, the higher it is, the more chance it'll spawn. [WILL CHANGE] 
- `SizeRange`: [min, max] size. A random value will be generated using these values when the asset gets placed in the world.
- `Interactions`: A list of [**AssetInteractions**](https://github.com/Koxel/Koxel/wiki/Adding-AssetInteractions). You should enter their name property here.

#### Note: you can leave out any attributes you don't want to configure and a default value will be used.


#### Example
```
{
    "Name": "Small Tree",
    "Model": "Tree",
    "SpawnChance": 3,
    "SizeRange": [0.2, 0.5],
    "Interactions": ["Cut Down"]
}
```
