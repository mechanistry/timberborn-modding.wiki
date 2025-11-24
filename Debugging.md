There are several tools that can help you debug and test your mod. The main one is the `Debug.Log` method, which lets you write messages to the console and player logs. By default, you can open the in-game console using `Alt + ~`. Logs are also saved to the log file that you can find in following directories:

* **Windows:** `C:\Users\[user]\AppData\LocalLow\Mechanistry\Timberborn`
* **macOS:** `~/Library/Logs/Mechanistry/Timberborn`

---

## Dev mode

To enable or disable developer mode, press `Shift + Alt + Z`.

<div align="center">
  <img width="960" src="images/dev-mode.png" />
  <br><br>
</div>

Developer mode adds several new controls to the game’s UI, for example:

* A panel with developer commands on the left.
* Debugging and control sections in the Entity panel on the right.
* New tools in the bottom toolbar, such as the Beaver spawning tool or objects from the map editor.

In addition, it enables several useful keyboard shortcuts, such as `4`, `5`, `7`, `8`, and `Shift + 1` for time control, or `Ctrl`/`Cmd` and `Shift` modifiers that change the default behavior of some tools (e.g., unlocking and spawning buildings or plants instantly).

---

## Debug mode

Debug mode can be toggled using **Shift + Alt + X**. It opens two panels that are particularly useful when testing your mod:
* **Debug mode panel** - displays diagnostics for various game systems, such as water, terrain, and time.
* **Object debugger** - lets you inspect the values of fields for all singletons or components of a selected entity.

<div align="center">
  <img width="960" src="images/debug-mode.png" />
</div>

---

## Blueprint viewer

If you want to see how a certain entity is defined, there is a `Show Blueprint` button in the entity panel. It opens a popup displaying the complete Blueprint content used to create that entity. This button is only visible when [[dev mode|Debugging#Dev-mode]] is enabled.



---

<div align="center">

← [[User interface]] | [[Unity setup]] →

</div>