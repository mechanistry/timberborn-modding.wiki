Mod Builder is a tool that compiles your mod so it’s ready to be used in the game. To open it, select `Timberborn → Show Mod Builder` from the Unity toolbar.

<div align="center">
  <img width="527" src="images/mod-builder.png" />
  <br><br>
</div>

The top section of the Mod Builder lists all mods found in the project. For a mod to be recognized, it must be placed in the `Assets/Mods/<mod_name>` directory and contain a [[valid manifest file|Mod directory structure#manifest]]. Checkboxes determine which mods should be built.

The [[Compatibility version|Mod directory structure#compatibility-versions]] field allows you to specify the version of the mods being built. You can leave it blank if you don’t want to use this feature.

The **Build type** tabs determine how mods are built.  
- **Dev build** allows you to skip certain steps to speed up the process.  
- **Clean build** is recommended when preparing a release version of your mod. This option can also generate a ZIP file ready for upload to mod.io.

Clicking **Build** starts the process. If it succeeds, you’ll see a `Build completed successfully` message in the console.

At the bottom, there are post-build actions you can trigger, such as opening the mods directory or launching the game via Steam or from a custom path. If you specify a settlement and save name, the game will skip the main menu and load that save automatically.

---

## Mod project structure

There are a few rules that must be followed for a mod to build correctly (note that they are about your mod project in Unity, not the built mod used by the game):

* The **manifest file** must be placed in the root directory of your **mod project**.
* All **scripts** should be stored in subdirectories of your choice and wrapped in assembly definition files.
* Assets that need to be packed into AssetBundles must be placed inside the `AssetBundles` subdirectory.
  * Assets loadable by the game’s AssetLoader (which covers most assets) should be stored in a `Resources` subdirectory inside `AssetBundles`.
* Files that should be copied directly to the built mod’s directory go into the `Data` subdirectory.  
  * If you’re using compatibility versions, these files will be copied into the corresponding version subdirectory.
* Files that should be copied to the root directory of the **built mod** go into the `Root` subdirectory.

---

<div align="center">

← [[Asset importer]] | [[Blueprint Editor]] →

</div>