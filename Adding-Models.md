#### To follow this, you should've followed [Setting up the Koxel AssetBundle Creator](https://github.com/Koxel/Koxel/wiki/Setting-up-the-Koxel-AssetBundle-Creator) first.
To add models to your mod, first open the Koxel AssetBundle Creator project in Unity.

1. Create your mod folder and a models folder inside of it, if you haven't already.
2. Drag in any models that you want to be added, format shouldn't matter as long as Unity accepts it.
3. In your model import settings (in the `Inspector`) configure your model to fit your needs. Main thing to note here is that you can do `Generate Colliders`. 
4. To give the model correct materials, you have to either   
4.1. Go to the `Materials` tab and click `Extract Materials`. Use a `Materials` folder inside of the `Models` folder.  
4.2. Drag already existing materials from other extracted models in the `Remapped Materials` section.

#### Your newly extracted materials will probably look weird. To fix this, change the `Smoothness` of the material to 0.5.