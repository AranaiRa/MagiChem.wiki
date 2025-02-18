### Template
```
{
  "type": "magichem:sublimation_ritual",
  "object": {
    "item": "A",
    "count": B
  },
  "materia_type_one": { "item": "C", "count": D },
  "materia_type_two": { "item": "C", "count": D },
  "components": [
    { "item": "E" },
    { "item": "E" },
    { "item": "E" }
  ]
}
```

***

### A and B - Item Slug and Integer
The item (eg: `minecraft:dirt`) that's crafted by the ritual. Count determines how many are in the stack.

### C and D - Item Slug (MagiChem Materia) and Integer
The materia items (eg: `magichem:admixture_whimsy`) to be infused into the item ingredients.

You must use exactly two types of materia for Sublimation Ritual recipes.

### E - Item Slug
What items get consumed by the recipe. There's no count parameter here, you can only put one item on a ritual rune.

You must use exactly three item ingredients for Sublimation Ritual recipes.

***

### Description
These recipes allow the Ritual of the Balanced Scales to infuse materia into a collection of items to create something new. Most Sublimation Ritual recipes can also be found on the Nexus in a more convenient or cost-effective manner (or both), though this requires a different recipe file.

There's no tier gating in this recipe type because the player is supposed to completely replace the Ritual of the Balanced Scales with the Alchemical Nexus at tier 2.

If you're looking for Sublimations performed with the Alchemical Nexus, check out the [Sublimation](https://github.com/AranaiRa/MagiChem/wiki/Sublimation) page instead.

![image](https://github.com/user-attachments/assets/fd7484f9-e274-4539-a8b9-f3b703a628f0)

