### Some AssetActions in your sequence require additional data per TileAsset. Make sure to check the [**AssetActions Reference**](https://github.com/Koxel/Koxel/wiki/AssetActions) for what you need to add.  
  
#### Adding ActionData to a TileAsset
1. Go to the folder of the TileAsset that you want to give ActionData.
2. Create a new file called `YourTileAsset.actiondata.json` (`SmallTree.actiondata.json`). `YourTileAsset` *has* to be the same name as your `YourTileAsset.asset.json`!
3. Open this file in an editor.
4. Paste in the basic template for an AssetAction.
```
{
    "ActionName": [
        
    ]
}
```
5. Configure this to your wishes.

#### Note: `ActionName` has to be the same name as the name in the sequence.

#### Example:
```
{
    "DropItems": [
        {
            "Item": "Wood Log",
            "Chance": 20
        },
        {
            "Item": "Wood Log",
            "Chance": 20
        }
    ]
}
```