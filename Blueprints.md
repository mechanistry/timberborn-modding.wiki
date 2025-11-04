You can modify and extend many aspects of the game without using code, Unity, or other mods simply by placing a `.blueprint.json` file in the correct folder. We call these files **Blueprints**.

For example, the game stores the Blueprint for the Log good in this file:

```
Blueprints/Goods/Good.Log.blueprint.json
```

And it looks like that:
```json
{
  "GoodSpec": {
    "Id": "Log",
    "BackwardCompatibleIds": [],
    "ConsumptionEffects": [],
    "GoodType": "Pileable",
    "StockpileVisualization": "Log",
    "VisibleContainer": "Log",
    "ContainerColor": {
      "r": 0.0,
      "g": 0.0,
      "b": 0.0,
      "a": 0.0
    },
    "ContainerMaterial": "",
    "CarryingAnimation": "CarryOnArm",
    "Weight": 6,
    "GoodGroupId": "Materials",
    "GoodOrder": 1000,
    "Icon": "Sprites/Goods/LogIcon",
    "ForceImport": true,
    "DisplayNameLocKey": "Good.Log.DisplayName",
    "PluralDisplayNameLocKey": "Good.Log.PluralDisplayName"
  }
}
```

---

You can use Blueprints to add or modify:

* Buildings
* Factions
* Needs
* Goods
* Recipes
* Key bindings
* And more, the list is constantly expanding

You can take a quick look at the built-in Blueprints by using the in-game [[Show Blueprint|Debugging#Blueprint viewer]] feature.

To access all of them at once, you can either extract them [[from the game’s build|Assets#Accessing game assets]] or retrieve them using the modding tools' [[Asset importer]].

The [[Quick start]] example also demonstrates some of the most common uses of Blueprints.

---

## Structure

### Specs

Blueprints are composed of smaller components called **Specs**. While most Blueprints specifying various aspects of the game - such as goods or factions - are built using a single Spec, you can also see many examples of multiple Specs being used in template Blueprints. These templates define entities that appear in the game, such as buildings or plants. 

Example:
```json
{
  "BuildingSpec": {
    // Specifies basic building information
  },
  "BuildingModelSpec": {
    // Specifies models used by the building
  },
  "WorkplaceSpec": {
    // Specifies workplace
  }
  [...]
}
```

Click [[here|Timberborn-architecture#Specs]] if you want to learn how to write your own Spec.

---

### Children

Most template Blueprints also define a **Children** property. It is used to recreate the hierarchy of a game object spawned from that template.  

The example below shows the Bakery hierarchy, which (as for most buildings) is divided into `#Finished` and `#Unfinished` versions. The latter is further divided into construction site stages.

```json
{
  [...]
  "Children": {
    "#Finished": {
      "TimbermeshSpec": {
        "Model": "Buildings/Food/Bakery/Bakery.Folktails.Model"
      },
      "CollidersSpec": {
        [...]
      }
    },
    "#Unfinished": {
      "Children": {
        "ConstructionBase2x3#nested": {
          "BlueprintPath": "ConstructionBases/ConstructionBase2x3/ConstructionBase2x3.blueprint"
        },
        "ConstructionStage0": {
          "TimbermeshSpec": {
            "Model": "Buildings/Food/Bakery/Bakery.Folktails.ConstructionStage0.Model"
          },
          "CollidersSpec": {
            [...]
          }
        }
      }
    }
  }
```

---

### Nested Blueprints

In the example above, `ConstructionBase2x3` is defined as `#nested`. This means that when this building is spawned, the referenced Blueprint will be spawned at that point in the hierarchy. This allows easy reuse of Blueprints across the project - construction sites are a good example.

A nested Blueprint can be modified to meet the needs of the referencing Blueprint. It uses the concept of [[modifying existing Blueprints|Blueprints#Modifying-Blueprints]].

Below is an example of a nested Blueprint with a changed rotation and position:

```json
{
  "#Unfinished": {
    "Children": {
      "ConstructionBase1x2#nested": {
        "BlueprintPath": "ConstructionBases/ConstructionBase1x2/ConstructionBase1x2.blueprint",
        "Modification": {
          "TransformSpec": {
            "Position": { "X": 0.0, "Y": 0.0, "Z": 2.0 },
            "Rotation": { "X": 0.0, "Y": 90.0, "Z": 0.0 },
            "Scale": { "X": 1.0, "Y": 1.0, "Z": 1.0 }
          }
        }
      }
    }
  }
}
```

---

## Modifying Blueprints

If your mod contains a Blueprint file under a different path than any existing Blueprint, it is treated as a **new Blueprint** - for example, a new need or a new good.

If your mod contains a Blueprint file under the same path as an existing Blueprint, your version **modifies the original** according to the following rules:

* Fields with the same name replace the original values.
* Fields omitted from your file retain their original values.
* By default, list fields are overwritten by your version.
* List fields with a `#append` postfix add new elements to the existing list, ignoring duplicates.
* List fields with a `#remove` postfix remove the specified elements.
* Fields with a `#delete` postfix are deleted entirely.

Example - modifying carrots:
```json
{
  "GoodSpec": {
    "ConsumptionEffects#append": [
      {
        "NeedId": "Thirst",
        "Points": 0.3
      }
    ],
    "Weight": 2
  }
}
```
If you place this in `Blueprints/Goods/Good.Carrot.blueprint.json`, carrots will become twice as heavy and will satisfy thirst in addition to hunger.

To use the `#remove` keyword, you need to specify the entire object you want to remove from an array. For example, the Blueprint shown below will remove the Plank cost of a building if the building it modifies requires 10 Planks to be built.
```json
{
  "BuildingSpec": {
    "BuildingCost#remove": [
      {
        "Id": "Plank",
        "Amount": 10
      }
    ]
  }
}
```

The main use of the `#delete` keyword is to remove entire Specs from a Blueprint:
```json
{
  "WorkplaceWorkerOutfitSpec#delete": { }
}
```

If you apply the change shown above to any workplace that makes its workers wear outfits (e.g. District Center, Farmhouse), the building will lose this feature. Note that in this case, you don’t need to specify the entire content of the object - it can remain empty.

---

If multiple mods modify the same Blueprint, the **loading priority** determines the order in which changes are applied. The mod with the highest priority applies its changes first.

If a file name ends with `.optional.blueprint.json` (for example, `Need.Beaver.Sport.optional.blueprint.json`), it modifies an existing Blueprint only if that Blueprint already exists in the base game or another mod. Otherwise, it is ignored. This allows for compatibility between mods.

---

<div align="center">

← [[Mod directory structure]] | [[Translations]] →

</div>