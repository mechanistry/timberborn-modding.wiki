After importing assets from the game’s build, you gain access to the **Blueprint Editor** - a custom Unity inspector that simplifies working with Blueprints. It provides controls for modifying, creating, and deleting **Specs**, **Children**, and **NestedPrefabs** of a Blueprint.

To create a new Blueprint, you can simply add a text file with the `.blueprint.json` extension to your project or use the `Create → Blueprint` option available in the right-click context menu.

<div align="center">
  <img width="599" src="images/blueprint-editor.png" />
</div>

---

At the top of the Blueprint Editor, there is a **Preview** button that opens the preview stage of the Blueprint, where you can see its models and hierarchy. 

Some Specs may display helpful indicators, handles, and wireframes. You can control their visibility using the **Blueprint Preview Overlay**, which can be enabled from the Overlay Menu (`BP` button). The visibility of individual objects is controlled by the “eye” toggle in the inspector, next to the field displaying the child’s name.

<div align="center">
  <img width="826" src="images/blueprint-preview.png" />
</div>

---

Below the generated inspector, there is a text field containing the Blueprint’s JSON content. Note that the Blueprint Editor automatically fills in any missing fields. If you want to create a [[modifying Blueprint|Blueprints#modifying-blueprints]], enable the `Disable Blueprint validation` checkbox - this disables the default validation behavior of the editor.

<div align="center">
  <img width="562" src="images/blueprint-validation.png" />
</div>

---

It is also worth mentioning that you can freely modify the properties of nested Blueprints using the Blueprint Editor. The proper modification JSON will be generated and saved automatically in your Blueprint.

---

<div align="center">

← [[Mod Builder]] | [[Coding basics]] →

</div>