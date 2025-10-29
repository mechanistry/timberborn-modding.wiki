The easiest way to create your first mod is by using one of the templates available in the game. Open the **Mod Manager** in the main menu and click the `Create new mod` button.

<div align="center">
  <img width="641" src="images/create-mod.png" />
  <br><br>
</div>

Choose the default **Example building** template, enter a name for your mod, confirm, and voilà - your mod will be created.

To test it, restart the game and start a Folktails playthrough. The *Jam Stove* should appear under the **Food** buildings category.

<div align="center">
  <img width="641" src="images/jam-stove.png" />
  <br><br>
</div>

You can test it immediately by enabling [[dev-mode|Debugging#dev-mode]] with `Shift + Alt + Z`, and placing the building while holding `Ctrl` or `Cmd`.

---

## Making some adjustments

Your mod was created at the `Documents/Timberborn/Mods` path, where all local mods should be stored. Inside it, you’ll find all the assets used to define your mod: model, icons, English localization, and Blueprints. Let’s focus on the latter, as Blueprints define nearly everything in the game and are therefore the main tool for modders.

Inside the `Blueprints/Recipes` directory, you’ll find the `Recipe.BerryBun.blueprint.json` file. It defines the recipe for **Berry Buns** added by this mod. It specifies what is consumed and produced, the duration of the process, and UI-related properties - icon and display name.

Water might be helpful in preparing dough, so let’s add it as an additional ingredient to the recipe. Find this section:

```json
"Ingredients": [      
  {
    "Id": "WheatFlour",
    "Amount": 1
  },
  {
    "Id": "BerryJam",
    "Amount": 1
  }
],
```

And add water as an ingredient:

```json
"Ingredients": [
  {
    "Id": "WheatFlour",
    "Amount": 1
  },
  {
    "Id": "BerryJam",
    "Amount": 1
  },
  {
    "Id": "Water",
    "Amount": 1
  }
],
```

This recipe is added to the base game’s Bakery building using `Buildings/Food/Bakery/Bakery.Folktails.blueprint.json`. This is a modifying Blueprint, that only changes specified properties of the original, built-in one. 

Bakeries may now be a bit busier because of the new recipe, so let’s address that by increasing the maximum number of workers in that Blueprint:

```json
{
  "ManufactorySpec": {
    "ProductionRecipeIds#append": [
      "BerryBun"
    ]
  },
  "WorkplaceSpec": {
    "MaxWorkers": 2
  }
}
```

When you launch the game again, you should see the changes you made: the **Berry Bun** recipe now requires an additional ingredient, and the **Bakery** can employ two workers.

You can read more about modifying Blueprints [[here|Blueprints#modifying-blueprints]].

---

<div align="center">

← [[Home]] | [[Mod templates]] →

</div>