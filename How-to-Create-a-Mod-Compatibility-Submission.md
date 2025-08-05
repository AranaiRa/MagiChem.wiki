# Recipes
The biggest task for setting up a mod compatibility datapack is assigning a Distillation/Fabrication recipe to all (or most) obtainable items added by the mod. Since you're building a pack to be submitted as part of MagiChem's out-of-the-box cross-mod compatibility, the recipe requires an additional block to tell Forge/NeoForged not to try to load the recipe if your mod isn't loaded. Use the template below to get started.

```
{
  "type": "forge:conditional",
  "recipes": [
    {
      "conditions": [
        {
          "type": "forge:mod_loaded",
          "modid": "yourmodidhere"
        }
      ],
      "recipe": //PASTE THE RECIPE FORMAT HERE, DON'T FORGET TO INDENT//
    }
  ]
}
```

You can find breakdowns on how each of the MagiChem recipe types work on the sidebar to the right. Copy everything in the page's recipe template, select everything between the `//` in the template above, and paste it.