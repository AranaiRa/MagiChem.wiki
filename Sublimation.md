### Template
```
{
  "type": "magichem:sublimation",
  "tier": A,
  "wisdom": B,
  "object": {
    "item": "C",
    "count": D
  },
  "stages": [
    {
      "experience": E,
      "components": [
        { "item": "F" },
        { "item": "F" },
        { "item": "F" },
        { "item": "F" },
        { "item": "F" }
      ],
      "materia": [
        { "item": "G", "count": H },
        { "item": "G", "count": H },
        { "item": "G", "count": H },
        { "item": "G", "count": H },
        { "item": "G", "count": H }
      ]
    },
    {
      "experience": E,
      "components": [
        { "item": "F" },
        { "item": "F" },
        { "item": "F" },
        { "item": "F" },
        { "item": "F" }
      ],
      "materia": [
        { "item": "G", "count": H },
        { "item": "G", "count": H },
        { "item": "G", "count": H },
        { "item": "G", "count": H },
        { "item": "G", "count": H }
      ]
    }
  ]
}
```

***

### A - Integer
What tier this recipe becomes selectable in the Nexus's recipe picker. Obviously, this must be a number between 1 and 5, you cannot enable tier 0 Sublimation recipes.

### B - Integer
This parameter will currently only break your recipe if set to a value other than 0. It will become a critical part of the recipe come MagiChem 0.5.0, but until then always set this to 0.

### C & D - Item Slug and Integer
What item (eg: `minecraft:dirt`) gets created at the end of the recipe process. The Count parameter is optional, leaving it at 1 will have the same result as deleting it.

### E - Integer
The amount of additional experience, in points, consumed by this recipe stage. The points will be converted to an Academic Slurry cost based on what MagiChem's slurry per experience point config is set to.

This is independent of the base Slurry cost per stage that the Nexus applies based on its current power setting. Only set this to a value higher than 0 if you want an _extra_ experience cost.

### F - Item Slug
An item consumed as part of a recipe stage. Each stage must have a minimum of one item and can have no more than five items.

There is no count parameter here, recipe stages can only consume a single item per slot. If you want to use more than one of a single item, you'll need to assign it as more than one of the required items.

### G & H - Item Slug and Integer
The materia items (eg: `magichem:admixture_whimsy`) to be infused into the item ingredients. Unlike the recipe result above, the count parameter is mandatory here. You must use at least one and can use up to five materia types in each recipe stage.

***

### Description
These recipes allow the Nexus to infuse materia into a collection of items to create something new. Sublimation recipes are somewhat unique in that they can have up to five stages, each requiring different items and materia, consuming more Academic Slurry, and having more and more ornate visual effects. You must include at least one stage.

If you're looking for Sublimations performed with the Ritual of the Balanced, check out the [Ritual Sublimation](https://github.com/AranaiRa/MagiChem/wiki/Sublimation-Ritual) page instead.

![image](https://github.com/user-attachments/assets/0d4707e0-8ea6-4852-b8dc-93a56da97317)

