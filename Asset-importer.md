The asset import popup appears when the project cannot find Timberborn’s scripts or assets on launch. You can always trigger it manually by selecting `Timberborn → Import Timberborn DLLs and assets` from the Unity toolbar - something you should generally do after every game update.

---

## What’s being imported?

### DLLs

This includes the entire game codebase along with some external libraries it uses. All DLLs are placed in the `Assets/Plugins/Timberborn` directory. After the import, you should be able to reference them in your code or create Blueprints using built-in Specs.

Note that the modding tools come with a **code publicizer**, which means your mod will have access to the game’s private, protected, and internal code. For this to work at runtime, you need to set `allowUnsafeCode` to `true` in your mod’s `.asmdef` files, as shown in the HelloWorld and ShantySpeaker examples.

### Assets

Some of the game’s assets are imported during this process:

* **Blueprints** – provide insight into how most game elements are defined.  
  They are placed at the same relative paths the game uses (relative to the `Resources` directory).  
  If you want to modify any of these, you must preserve that path.

* **Localizations** – CSV files containing all in-game translations.  
  Useful if you want to change or add new text, or even translate the game into a completely new language.

* **Shaders** – help you create materials that visually match the game’s style.

* **UI elements** – `.uss` and `.uxml` files showing how the game’s user interface is structured.

All these assets are stored under `Assets/Tools/ImportedAssets`.

### Editor tools

These are internal tools used by the developers during game production, mostly connected to the [[Blueprint editor]], which will help you to create and tweak Blueprints. They are also placed under `Assets/Tools/ImportedAssets`.

---

## How to retrieve these files without using the modding tools?

Assets are stored in ZIP files inside the game’s build:

- **Windows:** `<build_path>/Timberborn_Data/StreamingAssets/`
- **macOS:** `<build_path>/Contents/Resources/Data/StreamingAssets/`

DLL files can be found in:

- **Windows:** `<build_path>/Timberborn_Data/Managed/`
- **macOS:** `<build_path>/Contents/Resources/Data/Managed/`

---

<div align="center">

← [[Unity setup]] | [[Mod Builder]] →

</div>