## Unity modding tools

The [[timberborn-modding|https://github.com/mechanistry/timberborn-modding]] repository contains a Unity project designed to make mod creation easier. It includes tools for automatically importing Timberborn DLLs and assets, as well as building mods. It also prepares a .NET solution so you can start writing code right away.

It contains four example mods showcasing the basic modding possibilities - adding new buildings, writing custom scripts, and overwriting existing game elements.

Keep in mind that many mods do not require Unity. For example, [[modifying existing blueprints|Blueprints#modifying-blueprints]] or [[adding new translations|Translations]] can be done without using Unity. However, you will likely need Unity when doing more advanced work, such as adding custom materials, particles, or UI elements.

---

## Branches

The main branch of the Unity modding tools is kept up to date with the latest game version, including the Experimental branch.

If you want to create mods for the Stable version of the game, and it differs from the Experimental version, you can switch to the appropriate update branch. For example, if version 1.1 is being tested on the Experimental branch, you can switch to the update-1.0 branch to create mods for the Stable 1.0 release.

---

## Quick start

1. Download **Unity Hub** and use it to install the same Unity version specified in [this file](https://github.com/mechanistry/timberborn-modding/blob/main/ProjectSettings/ProjectVersion.txt).
    - Make sure to install **Windows Build Support** and **Mac Build Support** modules.
2. Download [[this project|https://github.com/mechanistry/timberborn-modding]].
3. Add the project to Unity Hub, but do not open it yet.
4. In Unity Hub, add `-disable-assembly-updater` as a command-line argument for the project.
5. Open the project and **do not** enter Safe Mode - select **Ignore** when prompted.
6. You should see a prompt asking you to import Timberborn libraries. Select the folder where Timberborn is installed.
    - You can always trigger this import manually by selecting `Timberborn → Import Timberborn DLLs and assets` from the Unity toolbar.
7. Wait for the import to complete and for the project to open.
8. In the Unity toolbar, click `Timberborn → Show Mod Builder`. There, you can choose whether to build all or only selected mods found in the project.
    - The Mod Builder places the resulting files in `Documents/Timberborn/Mods`, including your code and asset bundles.
    - You need both Windows and Mac Build Support modules installed, as the builder creates AssetBundles for both platforms.

If you start Timberborn, you should now see your mod in the **Mod Manager**.

---

## Installing modding tools only (advanced)

Instead of cloning this repository and using it as a base for your mods, as described above, you can install only the modding tools. To do so, open the **Package Manager** in your Unity project and add the following package using the “Install package from Git URL” option: `https://github.com/mechanistry/timberborn-modding.git?path=/Assets/Tools`

<div align="center">
  <img width="692" src="images/package-manager.png" />
  <br><br>
</div>

Remember to update the package to the latest version from time to time. If you want, you can switch to a specific branch or commit using the advanced options described in the [Unity documentation](https://docs.unity3d.com/Manual/upm-git.html#revision).


---

<div align="center">

← [[Debugging]] | [[Asset importer]] →

</div>