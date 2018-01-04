#### Creating a new mod is really simple.  
Go to the `Mods` folder in your Koxel installation folder and create a new folder with your mod's name, for example `TutorialMod`.  

#### To actually load the mod in the game:  
1. Navigate back the the Koxel installation folder, open the Game folder.
2. This contains a file called `mods.json`. Open this with your preferred editor.
3. To load more mods, you need to add them to the list called Mods. For example:  
```
{
    "Mods": [
        "Koxel",
        "TutorialMod"
    ]
}
```

#### Now you can add all the stuff you want to add in your mod!
- [TileAssets](https://github.com/Koxel/Koxel/wiki/Adding-TileAssets)
- [Items](https://github.com/Koxel/Koxel/wiki/Adding-Items)