### The Koxel AssetBundle Creator is only meant for adding models to your mod (more later).  
The Koxel AssetBundle Creator is a Unity project, so it requires you to open it with the Unity Editor.

1. Download or Clone the following repository: [Koxel-AssetBundle-Creator](https://github.com/Koxel/Koxel-AssetBundle-Creator).
2. Open Unity and click `Open`. 
3. Navigate to the project folder and open it.

#### Add your mod.
This is *not* your actual mod folder, just for organizing the folders. **Create a new folder with only the AssetBundle folders like `Models`**.
1. Right-click in the `Project` view and `Create` -> `Folder`, call it `YourModName`.
2. Create a folder for every different assetbundle you want to create. (E.g. `Models`)  
  
#### Building AssetBundles
When you've added all your models and stuff, you have to build it.  
1. In the editor, go to the mod folder you created.
2. Select your models folder (this should include all materials and models) and right-click, choose `Select Dependencies`.
3. Everything should be selected. In the Inspector window, at the bottom, there is a tab `Asset Labels` and under that `AssetBundle`. 
4. Click the drop-down box next to `AssetBundle` and select your asset bundle. 
5. If you don't yet have created your models assetbundle, click new and call it `yourmodname_bundle` (for models: `yourmodname_models`).
6. Now in the top of the editor, click `Assets` in the toolbar, then choose `Build AssetBundles`.
7. Your assetbundles should be built to `Assets/AssetBundles` folder of this project.
  
#### There is a naming rule that applies to assetbundles. Always name them `yourmodname_` + `bundle`. Bundle has to be a known name by the game. So for a models bundle: `pixelmod_models`.