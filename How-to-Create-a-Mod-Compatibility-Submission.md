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

### Example
Let's say you want to add a Vitriolation recipe to Botania that turns a piece of Floral Fertilizer into a handful of Pasture Seeds. Start by copying the template above into an editor of choice.

<img width="619" height="323" alt="image" src="https://github.com/user-attachments/assets/aa1a96a1-fd1f-4375-9a42-b57f568f3716" />

Since this is a Botania recipe, we want to change the `modid` field from `yourmodidhere` to `botania`. Next, we want to select everything between the `//` characters next to the `recipe` field.

<img width="612" height="319" alt="image" src="https://github.com/user-attachments/assets/8644a253-9127-45d8-87b7-de4b0487c873" />

Now we navigate over to the [Vitriolation](https://github.com/AranaiRa/MagiChem/wiki/Vitriolation) page and copy its template. Then we paste it over top of our selected text (and indent if necessary; an IDE will do this automatically, but something like Notepad++ will not).

<img width="696" height="536" alt="image" src="https://github.com/user-attachments/assets/82a5a8f3-705c-4118-abf7-95b95bc15254" />

Now we just change the values to match our vision for the recipe. Follow the guide on the associated recipe page (in our case, the [Vitriolation](https://github.com/AranaiRa/MagiChem/wiki/Vitriolation) page) if you're unsure of what to do with each parameter.
* The recipe uses an acid, so the `inputFluidOverride` line can be deleted.
* 200mB of acid seems high, so we reduce `acidConsumed` to 40mB.
* Ten seconds (20 ticks * 10 seconds) seems fine for using Simple Acid, so `duration` gets left as-is.
* We change `inputItem/item` to `botania:fertilizer` and `inputItem/count` to 1.
* We change `resultItem/item` to `botania:grass_seeds` and `resultItem/count` to 20.
* The recipe does not have a result fluid, so the `resultFluid` and `outputForCodex` lines can be deleted.
* We make sure to clean up the trailing comma left at the end of the `resultItem` line since it's now the last line of the recipe.

<img width="565" height="468" alt="image" src="https://github.com/user-attachments/assets/295dae9e-f440-4afa-a977-742ceaacdd9b" />

And with that, our recipe is ready! We can load in a datapack in our modded instance and check to see if our recipe shows up in JEI by looking up either uses for Floral Fertilizer or recipes for Pasture Seeds.

<img width="673" height="887" alt="image" src="https://github.com/user-attachments/assets/0d1efece-bece-4686-b938-e96c6161dfc7" />

* The recipe does not have an output fluid