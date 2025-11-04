Modding tools will automatically set up your IDE to work with Timberborn’s code. However, if you want to create mods without using Unity, you can also create your own C# project and manually reference the game’s DLLs. You can find them here:

- **Windows:** `<installation_path>/Timberborn_Data/Managed/`
- **macOS:** `<installation_path>/Contents/Resources/Data/Managed/`

After building your project, place the output DLLs anywhere in your mod’s directory. The game will automatically detect and load them during startup.

---

## Initialization tasks

After all DLLs are loaded, the game searches for all implementations of the `IModStarter` interface, creates their instances, and calls the `StartMod` method on them. This interface allows you to execute your own code when the game first starts - for example, to apply code modifications using Cecil, Harmony, or similar libraries - without using BepInEx or modifying the game’s installation directory.

The class implementing `IModStarter` must have a parameterless constructor.

You can use the `IModEnvironment` parameter to access the mod’s directory on disk.

Example:
```cs
public class MyFirstModStarter : IModStarter {

  public void StartMod(IModEnvironment modEnvironment) {
    Debug.Log("Hello world");
  }

}
```


---

<div align="center">

← [[Blueprint Editor]] | [[Timberborn architecture]] →

</div>
