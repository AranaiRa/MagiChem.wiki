### Template
```
{
  "type": "magichem:distillation_fabrication",
  "distill_only": A,
  "output_rate": B,
  "object": { "item": "C},
  "components": [
    { "item": "D", "count": E },
    { "item": "D", "count": E },
    { "item": "D", "count": E },
    { "item": "D", "count": E },
    { "item": "D", "count": E }
  ]
}
```

***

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

