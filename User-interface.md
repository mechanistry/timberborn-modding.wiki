Timberborn's user interface (UI) is built using Unity’s [[UI Toolkit|https://docs.unity3d.com/6000.2/Documentation/Manual/UIElements.html]].

It is defined by **UXML** (structure of elements) and **USS** (style of elements) files that are [[imported|Asset-importer#assets]] by the modding tools but can also be [[retrieved|Asset-importer#how-to-retrieve-these-files-without-using-the-modding-tools]] from the game’s build. Note that in modding tools these files have a `.txt` extension added to prevent errors and warnings caused by missing images.

---

## Adding your own USS and UXML files

Although USS and UXML files are regular text files, they cannot be loaded directly from disk - they must be packed into an AssetBundle. Let’s take a look at how the [[HelloWorld example mod|https://github.com/mechanistry/timberborn-modding/tree/main/Assets/Mods/HelloWorld]] defines a custom UI element:

<div align="center">
  <img width="907" src="images/hello-world.png" />
  <br><br>
</div>

Here’s what the UXML file looks like:

```xml
<ui:UXML xmlns:ui="UnityEngine.UIElements" xsi="http://www.w3.org/2001/XMLSchema-instance" engine="UnityEngine.UIElements" editor="UnityEditor.UIElements" noNamespaceSchemaLocation="../../UIElementsSchema/UIElements.xsd" editor-extension-mode="False">
    <ui:VisualElement name="HelloWorldWrapper" class="hello-world__wrapper">
        <Style src="/Assets/Mods/HelloWorld/AssetBundles/Resources/UI/Styles/HelloWorldStyle.uss" />
        <ui:Label name="HelloWorldLabel" text="Hello world!" class="hello-world__label" />
    </ui:VisualElement>
</ui:UXML>
```

It consists of two main elements - a label and its parent. Between them, a USS file is linked so that the UI Toolkit can find the classes used by these elements. Note that the USS link must be placed inside the root element of the UXML file. The USS file is defined as follows:

```css
.hello-world__wrapper {
    flex-grow: 1;
}

.hello-world__label {
    color: rgb(241, 0, 0);
    -unity-font-style: bold;
    align-self: flex-end;
    justify-content: flex-start;
    position: absolute;
    bottom: 50px;
    right: 10px;
    height: 20px;
}
```

This USS file defines the visual appearance of the UI elements. For example, you can see font and position properties being set here.

The final step is to create this element and attach it to the game’s UI, which is done using the `VisualElementLoader` and `UILayout` services:

```cs
namespace Mods.HelloWorld.Scripts {
  public class HelloWorldInitializer : ILoadableSingleton {

    private readonly UILayout _uiLayout;
    private readonly VisualElementLoader _visualElementLoader;

    public HelloWorldInitializer(UILayout uiLayout,
                                 VisualElementLoader visualElementLoader) {
      _uiLayout = uiLayout;
      _visualElementLoader = visualElementLoader;
    }

    public void Load() {
      var visualElement = _visualElementLoader.LoadVisualElement("HelloWorld");
      _uiLayout.AddBottomRight(visualElement, 0);
    }

  }
}
```

In the next sections, we will describe the most commonly used UI-related services.

---

## Localization

It's good practice to use the game's localization system for any text shown to a player. The first step is to define all new localization keys in the language file of your choice, as described [[here|Translations#adding-new-loc-keys]].

Once that’s done, you can pass the defined key to the `ILoc` service, which returns its text for the currently selected language.
```cs
_label.Text = _loc.T("MyMod.HelloLabel");
```

We recommend defining at least `enUS` keys, as they serve as the default when a key is not found for the current language. Otherwise (if the `enUS` version of the key is not present), the name of the localization key will be displayed instead.

---

## VisualElementLoader

`VisualElementLoader` is a service used for instantiating UI elements. Under the hood, it uses the regular `IAssetLoader`, so it follows the same rules when searching for UXML files. It also includes an additional feature - initializing every created `VisualElement` via `IVisualElementInitializer`s.

For example, `UISoundInitializer` checks if there are any elements with the `--click-sound` property set and, if so, plays that sound upon clicking the element.

After being created, the `VisualElement`, to be visible, must be attached to a panel or another visible `VisualElement`.

---

## UILayout

`UILayout` is the main class used to attach `VisualElement`s to the game’s main UI. If you want to add new panels that are not connected to any existing ones, you should probably use one of its public methods. For example, the HelloWorld mod uses its `AddBottomRight` method to add the label it creates to the bottom-right corner of the screen.

Note that this class is used only in the game and map editor. The main menu is mostly defined by the [[PanelStack|User-interface#PanelStack]].

---

## EntityPanel

The `EntityPanel` class controls the visibility of the right panel shown when any entity is selected. It is built from dozens of smaller `IEntityPanelFragment`s, each representing a part of it or the logic for a certain type of entity (e.g. `WorkplaceFragment`, which displays workplace controls).

<div align="center">
  <img width="468" src="images/entity-panel.png" />
  <br><br>
</div>

The HelloWorld mod also contains an example that adds a button to the Entity panel of all plants.

---

## PanelStack

The `PanelStack` service is used to display panels (represented by `IPanelController`) in the middle of the screen, often blocking everything behind them. Examples include `LoadGameBox`, `KeyBindingBox`, and `WonderCompletionPanel`.

---

## DialogBoxShower

`DialogBoxShower` is a class that lets you show simple popups on the screen. It is powered by the `PanelStack` described above, but it doesn’t require defining entire singletons and UXML files. Instead, it can be used directly through its convenient builder pattern. The two base versions of this popup use "Yes"/"No" and "Ok" buttons, but you can extend it to fit your needs.

<div align="center">
  <img width="702" src="images/dialog-box.png" />
  <br><br>
</div>

The HelloWorld mod uses this service through a button it adds to all plant Entity panels.

---

## Toolbar

The bottom bar buttons are defined on two layers: logic and UI. The logic layer is represented by the `ITool` interface, which defines what happens when the tool is selected. The UI part of the button can be any `VisualElement`, but it must be wrapped in a `BottomBarElement`. Both are often created using the `ToolButtonFactory`.

After being defined, a toolbar button must be added to the bottom bar by adding an `IBottomBarElementsProvider` to the multi-bound `BottomBarModule`. Once again, the HelloWorld mod contains an example of this.

Note that buttons for buildings available in the playthrough are created automatically based on the `PlaceableBlockObjectSpec`.

---

## Custom UI Elements

Timberborn defines several custom `VisualElement`s, the most notable being:

* **LocalizableX** (e.g. `LocalizableLabel`) - wraps basic `VisualElement`s and gives them the ability to be localized automatically by providing a `text-loc-key` attribute, used by `VisualElementLocalizer` class.
* **NineSliceX** (e.g. `NineSliceVisualElement`) - cuts the background image set via the `--background-image` USS property into nine slices, making it resizable.

You can see an example of both of these in the UXML below:

```xml
<ui:VisualElement name="Thumbnail" class="thumbnail">
    <cui:LocalizableLabel name="NoPreview" text="NoPreview" text-loc-key="Thumbnail.NoPreview" class="text--default thumbnail__no-preview" />
    <ui:Image name="ThumbnailImage" class="thumbnail__image">
        <cui:NineSliceVisualElement name="Frame" class="thumbnail__frame" />
    </ui:Image>
</ui:VisualElement>
```

---

<div align="center">

← [[Timberborn architecture]] | [[Debugging]] →

</div>

