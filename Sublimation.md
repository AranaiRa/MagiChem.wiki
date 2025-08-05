### Template
```
{
  "type": "magichem:sublimation",
  "tier": 2,
  "wisdom": 0,
  "required_advancement": "yourmodidhere:youradvancementidhere",
  "forbidden_advancement": "yourmodidhere:youradvancementidhere",
  "granted_advancement": "yourmodidhere:youradvancementidhere",
  "object": {
    "item": "yourmodidhere:youritemidhere",
    "count": 1
  },
  "stages": [
    {
      "experience": 0,
      "components": [
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" }
      ],
      "materia": [
        { "item": "magichem:essentia_something", "count": 10 },
        { "item": "magichem:admixture_something", "count": 10 },
        { "item": "magichem:admixture_something", "count": 10 },
        { "item": "magichem:admixture_something", "count": 10 },
        { "item": "magichem:essentia_something", "count": 10 }
      ]
    },
    {
      "experience": 0,
      "components": [
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" },
        { "item": "yourmodidhere:youradvancementidhere" }
      ],
      "materia": [
        { "item": "magichem:essentia_something", "count": 10 },
        { "item": "magichem:admixture_something", "count": 10 },
        { "item": "magichem:admixture_something", "count": 10 },
        { "item": "magichem:admixture_something", "count": 10 },
        { "item": "magichem:essentia_something", "count": 10 }
      ]
    }
  ]
}
```

***

`tier`: What tier this recipe becomes selectable in the Nexus's recipe picker. Obviously, this must be a number between 1 and 5, you cannot enable tier 0 Sublimation recipes. Sublimation recipes should generally be set to no lower than Tier 2, as the Nexus is not craftable at Tier 1.

`wisdom`: What level of Wisdom Stone is required for the recipe to appear in the recipe list.

* 0 - The recipe is always visible
* 1 - Ashen Wisdom Stone or better required
* 2 - Bleached Wisdom Stone or better required
* 3 - Yellowed Wisdom Stone or better required
* 4 - Flushed Wisdom Stone or better required
* 5 - Philosopher's Stone required 

`required_advancement`: The advancement that the player **must** have in order for the recipe to appear in the recipe list. This parameter is **optional**, if no advancement is required, just delete this line.

`forbidden_advancement`: The advancement that the player **must not** have; if a player has the advancement, the recipe will disappear from the recipe list. This parameter is **optional**, if no advancement is forbidden, just delete this line.

`granted_advancement`: The advancement that the player receives when this craft is completed for the first time. This parameter is **optional**, if no advancement is granted, just delete this line.

`object/item` & `object/count`: What item (eg: `minecraft:dirt`) gets created at the end of the recipe process. The Count parameter is optional, leaving it at 1 will have the same result as deleting it.

`stages/experience`: The amount of additional experience, in points, consumed by this recipe stage. The points will be converted to an Academic Slurry cost based on what MagiChem's slurry per experience point config is set to.

This is independent of the base Slurry cost per stage that the Nexus applies based on its current power setting. Only set this to a value higher than 0 if you want an _extra_ experience cost.

`stages/components/item`: An item consumed as part of a recipe stage. Each stage must have a minimum of one item and can have no more than five items.

There is no count parameter here, recipe stages can only consume a single item per slot. If you want to use more than one of a single item, you'll need to assign it as more than one of the required items.

`stages/materia/item` & `stages/materia/count`: The materia items (eg: `magichem:admixture_whimsy`) to be infused into the item ingredients. Unlike the recipe result above, the count parameter is mandatory here. You must use at least one and can use up to five materia types in each recipe stage.

Please follow the MagiChem style guide when setting up the order of materia in your recipe. Not adhering to this order won't break your datapack or anything, but it will save me work later when I integrate it into the mod if I don't have to go fix the materia order for consistency.

* First, elemental essentia in the order Ender → Earth → Water → Air → Fire → Arcane. Always use this order regardless of quantity.
* Next, admixtures in order of descending quantity (bigger stacks first). If multiple admixtures have the same quantity, list them in alphabetical order by their English name.
* Next, quality essentia in the order Conceptual → Verdant → Fleshy → Nourishing → Rotten → Mineral → Wrought → Precious. Always use this order regardless of quantity.
* Finally, alchemy essentia in the order Nigredo → Albedo → Citrinitas → Rubedo. Always use this order regardless of quantity.


***

### Description
These recipes allow the Nexus to infuse materia into a collection of items to create something new. Sublimation recipes are somewhat unique in that they can have up to five stages, each requiring different items and materia, consuming more Academic Slurry, and having more and more ornate visual effects. You must include at least one stage.

If you're looking for Sublimations performed with the **Ritual of the Balanced Scales**, check out the [Sublimation Ritual](https://github.com/AranaiRa/MagiChem/wiki/Sublimation-Ritual) page instead.

![image](https://github.com/user-attachments/assets/0d4707e0-8ea6-4852-b8dc-93a56da97317)

