### Template
```
{
  "type": "magichem:sublimation_ritual",
  "object": {
    "item": "yourmodidhere:youritemidhere",
    "count": 1
  },
  "materia_type_one": { "item": "magichem:admixture_something", "count": 10 },
  "materia_type_two": { "item": "magichem:admixture_something", "count": 10 },
  "components": [
    { "item": "yourmodidhere:youritemidhere" },
    { "item": "yourmodidhere:youritemidhere" },
    { "item": "yourmodidhere:youritemidhere" }
  ]
}
```

***

`object/item` & `object:count`: The item (eg: `minecraft:dirt`) that's crafted by the ritual. Count determines how many are in the stack.

`materia_type_one` & `materia_type_two`: The materia items (eg: `magichem:admixture_whimsy`) to be infused into the item ingredients.

You must use exactly two types of materia for Sublimation Ritual recipes.

`components/item`: What items get consumed by the recipe. There's no count parameter here, you can only put one item on a ritual rune.

You can use between one and three ingredient items per recipe.

***

### Description
These recipes allow the Ritual of the Balanced Scales to infuse materia into a collection of items to create something new. Most Sublimation Ritual recipes can also be found on the Nexus in a more convenient or cost-effective manner (or both), though this requires a different recipe file.

There's no tier gating in this recipe type because the player is supposed to completely replace the Ritual of the Balanced Scales with the Alchemical Nexus at tier 2.

If you're looking for Sublimations performed with the Alchemical Nexus, check out the [Sublimation](https://github.com/AranaiRa/MagiChem/wiki/Sublimation) page instead.

![image](https://github.com/user-attachments/assets/fd7484f9-e274-4539-a8b9-f3b703a628f0)

