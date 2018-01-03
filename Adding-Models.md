#### To follow this, you should've followed [Setting up the Koxel AssetBundle Creator](https://github.com/Koxel/Koxel/wiki/Setting-up-the-Koxel-AssetBundle-Creator) first.
To add models to your mod, first open the Koxel AssetBundle Creator project in Unity.

1. Create your mod folder and a models folder inside of it, if you haven't already.
2. Drag in any models that you want to be added, format shouldn't matter as long as Unity accepts it.
3. In your model import settings (in the `Inspector`) configure your model to fit your needs. Main thing to note here is that you can do `Generate Colliders`. 
4. To give the model correct materials, you have to either   
4.1. Go to the `Materials` tab and click `Extract Materials`. Use a `Materials` folder inside of the `Models` folder.  
4.2. Drag already existing materials from other extracted models in the `Remapped Materials` section.

#### Your newly extracted materials will probably look weird. To fix this, change the `Smoothness` of the material to 0.5.

Once you're done adding and configuring your models and materials, it's time to build the assetbundle.
1. In the editor, go to the mod folder you created.
2. Select your models folder (this should include all materials and models) and right-click, choose `Select Dependencies`.
3. Everything should be selected. In the Inspector window, at the bottom, there is a tab `Asset Labels` and under that `AssetBundle`. 
4. Click the drop-down box next to `AssetBundle` and select your asset bundle. 
5. If you don't yet have created your models assetbundle, click new and call it `yourmodname_models`.
6. Now in the top of the editor, click `Assets` in the toolbar, then choose `Build AssetBundles`.
7. Your assetbundles should be built to `Assets/AssetBundles` folder of this project.
8. To make them appear in the game, place `yourmodname_models` file (this does not have an file extension) in the root of your mod folder for the game (`Koxel/Mods/YourModName/yourmodname_models).

#### The file name of your imported models are the names you have to enter in the JSON files (without file extension).