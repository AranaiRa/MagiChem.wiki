### Template
```
{
  "type": "magichem:sublimation",
  "tier": A,
  "wisdom": B,
  "required_advancement": C,
  "forbidden_advancement": D,
  "granted_advancement": E,
  "object": {
    "item": "F",
    "count": G
  },
  "stages": [
    {
      "experience": H,
      "components": [
        { "item": "I" },
        { "item": "I" },
        { "item": "I" },
        { "item": "I" },
        { "item": "I" }
      ],
      "materia": [
        { "item": "J", "count": K },
        { "item": "J", "count": K },
        { "item": "J", "count": K },
        { "item": "J", "count": K },
        { "item": "J", "count": K }
      ]
    },
    {
      "experience": H,
      "components": [
        { "item": "I" },
        { "item": "I" },
        { "item": "I" },
        { "item": "I" },
        { "item": "I" }
      ],
      "materia": [
        { "item": "J", "count": K },
        { "item": "J", "count": K },
        { "item": "J", "count": K },
        { "item": "J", "count": K },
        { "item": "J", "count": K }
      ]
    }
  ]
}
```

***

### A - Integer
What tier this recipe becomes selectable in the Nexus's recipe picker. Obviously, this must be a number between 1 and 5, you cannot enable tier 0 Sublimation recipes. Sublimation recipes should generally be set to no lower than Tier 2, as the Nexus is not craftable at Tier 1.

### B - Integer
What level of Wisdom Stone is required for the recipe to appear in the recipe list.

* 0 - The recipe is always visible
* 1 - Ashen Wisdom Stone or better required
* 2 - Bleached Wisdom Stone or better required
* 3 - Yellowed Wisdom Stone or better required
* 4 - Flushed Wisdom Stone or better required
* 5 - Philosopher's Stone required 

### C - Resource Location
The advancement that the player **must** have in order for the recipe to appear in the recipe list. This parameter is **optional**, if no advancement is required, just delete this line.

### D - Resource Location
The advancement that the player **must not** have; if a player has the advancement, the recipe will disappear from the recipe list. This parameter is **optional**, if no advancement is forbidden, just delete this line.

### D - Resource Location
The advancement that the player receives when this craft is completed for the first time. This parameter is **optional**, if no advancement is granted, just delete this line.

### F & G - Item Slug and Integer
What item (eg: `minecraft:dirt`) gets created at the end of the recipe process. The Count parameter is optional, leaving it at 1 will have the same result as deleting it.

### H - Integer
The amount of additional experience, in points, consumed by this recipe stage. The points will be converted to an Academic Slurry cost based on what MagiChem's slurry per experience point config is set to.

This is independent of the base Slurry cost per stage that the Nexus applies based on its current power setting. Only set this to a value higher than 0 if you want an _extra_ experience cost.

### I - Item Slug
An item consumed as part of a recipe stage. Each stage must have a minimum of one item and can have no more than five items.

There is no count parameter here, recipe stages can only consume a single item per slot. If you want to use more than one of a single item, you'll need to assign it as more than one of the required items.

### J & K - Item Slug and Integer
The materia items (eg: `magichem:admixture_whimsy`) to be infused into the item ingredients. Unlike the recipe result above, the count parameter is mandatory here. You must use at least one and can use up to five materia types in each recipe stage.

***

### Description
These recipes allow the Nexus to infuse materia into a collection of items to create something new. Sublimation recipes are somewhat unique in that they can have up to five stages, each requiring different items and materia, consuming more Academic Slurry, and having more and more ornate visual effects. You must include at least one stage.

If you're looking for Sublimations performed with the **Ritual of the Balanced Scales**, check out the [Sublimation Ritual](https://github.com/AranaiRa/MagiChem/wiki/Sublimation-Ritual) page instead.

![image](https://github.com/user-attachments/assets/0d4707e0-8ea6-4852-b8dc-93a56da97317)

