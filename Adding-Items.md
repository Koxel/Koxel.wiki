An item will need info for both the in-world/3d version and the inventory/2d version.

#### Adding an Item
1. Find your mod's folder (see [**Locating the Mods Folder**](https://github.com/Koxel/Koxel/wiki/Setting-up-your-environment#step-02-locating-the-mods-folder)).
2. If you haven't already, create an `Items` folder to store all your Items.
3. Create a new folder called `YourItem` (e.g. `SmallBranch`), this is not required but it's good to have everything organised. 
4. Create a file called `YourItem.json` (e.g. `SmallBranch.json`).
6. Paste in the basic template for an Item.  
```
{
    "Name": "New Item",
    "Description": "New Description",
    "Sprite": "IconPath",
    "Model": "ModelName"
}
```
7. Configure this to your wishes.

#### Configuring your TileAsset
- `Name`: This is the name of your TileAsset that will be used by the game.  
- `Description`: Extra description of this item, used in the inventory.
- `Sprite`: This is the path + name to the sprite you want to use. This works between mods: Mod1/Sprites/SubFolder/CoolIcon.png will be found by every mod by doing SubFolder/CoolIcon.png.
- `Model`: This is the name of the model you want to use. This *has* to be the exact same as the model's file name (without file extension).

#### Note: you can leave out any attributes you don't want to configure and a default value will be used.


#### Example
```
{
    "Name": "Small Branch",
    "Description": "Useful for making tools.",
    "Sprite": "Icons/Items/SmallBranch.png",
    "Model": "SmallBranch"
}
```
