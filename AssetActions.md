#### Some AssetActions require additional [ActionData](https://github.com/Koxel/Koxel/wiki/Adding-ActionData).
#### This is a list of all currently implemented AssetActions.
* [DestroySelf](https://github.com/Koxel/Koxel/wiki/AssetActions#destroyself)
* [DropItems](https://github.com/Koxel/Koxel/wiki/AssetActions#dropitems)
* [AddToInv](https://github.com/Koxel/Koxel/wiki/AssetActions#addtoinv)

## Reference
### DestroySelf
**Description**: Destroys the object this is used on. This requires no extra ActionData.
***
### DropItems
**Description**: Drops an item at the location of the object this is used on.  
**ActionData Template**:
```
"DropItems": [
    {
        "Item": "ItemName",
        "Chance": 100
    },
    {
        "Item": "ItemName",
        "Chance": 50
    }
]
```
`Item`: Name of the item to drop.  
`Chance`: Chance to drop this item in percentages.
***
### AddToInv
**Description**: Adds items to the interacting player's inventory.  
**ActionData Template**:
```
"AddToInv": ["ItemName", "ItemName"]
```
`ItemName`: Name of the item to drop.  
***