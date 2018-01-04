### Step 01: Choosing an editor  
To be able to mod Koxel, you need to have a code or text editor. I personally use [Visual Studio Code](https://code.visualstudio.com/), but you can use other programs like Windows' Notepad, or [Notepad++](https://notepad-plus-plus.org/).  

### Step 02: Locating the mods folder  
1. Find your Koxel installation folder. 
2. Navigate to it in the file explorer.
3. Open the `Mods` folder.  
This is the folder where all of your mods should be placed in.
4. If you navigate back the the Koxel installation folder, open the `Game` folder.
5. This contains a file called `mods.json`. Open this with your preferred editor.
6. To load more mods, you need to add them to the list called `Mods`. For example:  
`{  
    "Mods": [  
        "Koxel",  
        "PixelMod"  
    ]  
}`  (this is case-sensitive).
#### Next: 