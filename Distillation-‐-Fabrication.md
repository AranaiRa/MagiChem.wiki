### Template
```
{
  "type": "magichem:distillation_fabrication",
  "wisdom": 6,
  "categories": 1,
  "output_rate": 1.0,
  "batch_size": 1,
  "object": { "item": "yourmodidhere:youritemidhere" },
  "components": [
    { "item": "magichem:essentia_something", "count": 1 },
    { "item": "magichem:admixture_something", "count": 1 },
    { "item": "magichem:admixture_something", "count": 1 },
    { "item": "magichem:admixture_something", "count": 1 },
    { "item": "magichem:essentia_something", "count": 1 }
  ]
}
```

***

`wisdom`: What tier of Wisdom Stone needs to be inserted in order to fabricate the item.
* 0: The item is always fabricatable.
* 1: An Ashen Wisdom Stone is required.
* 2: A Bleached Wisdom Stone is required.
* 3: A Yellowed Wisdom Stone is required.
* 4: A Flushed Wisdom Stone is required.
* 5: A Philosopher's Stone is required.
* 6: The item is never fabricatable.

`categories`: How the player gets the item; this is used by the Codex Materia for searching purposes. This is an integer value that uses the following keywords. If your item fits more than one category, just add the two numbers together (for example, if an item is both CRAFTED and TROPHY, that would be 17 because CRAFTED is 1 and TROPHY is 16). If this value is 0 the log file will throw a warning; you can search for it by looking for "is this intentional?" to double check that you've set categories on all your items properly.
* [1] CRAFTED: Items that the player has to create.
* [2] GATHERABLE: The item can be found in moderate to large quantities in the world if you know where to look.
* [4] FARMABLE: The item can be obtained in unlimited quantities by setting up a simple farm.
* [8] RENEWABLE: The item can be obtained in unlimited quantities, but doing so requires lots of automation logic or many steps.
* [16] TROPHY: The item drops from a mob.
* [32] RARE: The item is difficult to obtain, like a boss drop (which would be combined with TROPHY).

`output_rate`: If this value is lower than 1.0, distillation success rates will be proportionately lowered and fabrication will produce 1/rate (for example, an item with 0.333 output rate will produce its listed materia at 100% efficiency roughly every three items, and fabrication will make 3 at a time). This value must be as close to a 1/x fraction as possible (EG: 1.0, 0.5, 0.333, 0.25, 0.2, 0.166...). Values above 1.0 have no effect.

`batch_size`: If this is higher than 1, the batch size slider is enabled on the (Grand) Circle of Fabrication. Ideally, the maximum batch size shouldn't require any stack of materia to be larger than 64; doing so may cause problems when the device is being supplied with a construct or a Labyrinthine Navigator. Note that if the item has a reduced output rate, both numbers will impact the final amount (for example, an item with a 0.333 output rate and a batch size of 8 will produce 24 (1/0.333 x 8) items at maximum batch size).

`required_advancement`: A resource location for the advancement you need in order to see this recipe. The advancement only controls whether you can *fabricate* the item, you can always distill it. If you're not advancement-gating the recipe, just delete this line.

`forbidden_advancement`: A resource location for the advancement that will *remove* this recipe from (Grand) Circles of Fabrication. The advancement only controls whether you can *fabricate* the item, you can always distill it. If you're not advancement-gating the recipe, just delete this line.

`object`: The item you're either distilling or fabricating. This never includes a quantity, that's handled by output rates and batch size.

`components`: A Distillation/Fabrication recipe can use between one and five types of materia. Please follow the MagiChem style guide when setting up the order of materia in your recipe. Not adhering to this order won't break your datapack or anything, but it will save me work later when I integrate it into the mod if I don't have to go fix the materia order for consistency.
* First, elemental essentia in the order Ender → Earth → Water → Air → Fire → Arcane. Always use this order regardless of quantity.
* Next, admixtures in order of descending quantity (bigger stacks first). If multiple admixtures have the same quantity, list them in alphabetical order by their English name.
* Next, quality essentia in the order Conceptual → Verdant → Fleshy → Nourishing → Rotten → Mineral → Wrought → Precious. Always use this order regardless of quantity.
* Finally, alchemy essentia in the order Nigredo → Albedo → Citrinitas → Rubedo. Always use this order regardless of quantity.

### A - Boolean
Whether this item can only be distilled and not fabricated (`true`). If set to `false`, the item will also appear in the (Grand) Circle of Fabrication.

### B - Float
A multiplier to the rate at which the item will distill. This can be left at 1.0 for most recipes, but it's useful for splitting a single dram formulation amongst sub-products. For example, a Log is 1 Admixture of the Plant; planks therefore have an output rate of 0.25 (averaging one dram per 4 planks) and sticks have an output rate of 0.03125 (averaging one dram per 32 sticks).

If an item has a reduced output rate it will distill proportionately faster. All of our above examples (1 log, 4 planks, 32 sticks) will distill in about the same time and result in about the same average amount of materia.

### C - Item Slug
The item (eg: `minecraft:dirt`) that this alchemical formulation is associated with.

### D & E - Item Slug and Integer
The materia items (eg: `magichem:admixture_whimsy`) that make up the alchemical formulation. This MUST be MagiChem materia or you'll never get the recipe to craft. You need at least one materia/count pair and you can have no more than five pairs.

The count parameter can be anything up to 255; values higher than this may _appear_ to work in single player, but the value gets clamped down to a byte (0..255) on the backend. Values greater than 128 will make the item uncraftable because you cannot insert more than two stacks of the same kind of materia into a (Grand) Circle of Fabrication.

***

### Description
These recipes assign an alchemical formulation to an item or block and define whether it can be fabricated or not. The vast majority of default MagiChem recipes are actually not fabricatable; be careful what you allow the player to print with impunity.

![image](https://github.com/user-attachments/assets/4f8e7465-07b3-42a5-9c00-56ff2ed75f4f)

