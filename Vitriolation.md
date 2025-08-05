### Template
```
{
  "type": "magichem:vitriolation",
  "minimumAcidStrength": A,
  "inputFluidOverride": B,
  "acidConsumed": C,
  "duration": D,
  "inputItem": { "item": E, "count": F },
  "resultItem": { "item": G, "count": H }
  "resultFluid": { "fluid": I, "amount": J },
  "outputForCodex": K
}
```

***

### A - Integer
What acid strength is required to perform the craft. Acid strengths higher than this will reduce craft time and acid consumed.

### B - Fluid Slug
What specific fluid is required if the recipe doesn't use an acid. If you're using a fluid override, it's good practice to set `minimumAcidStrength` to 0. This parameter is **optional**, if you're not using a fluid override, just delete this line.

### C - Integer
The amount of fluid, in mB, that is consumed on a successful craft. This should be a multiple of 4.

The amount you put in here will only be used if an acid of equal strength (or a fluid override) is used. An acid one strength higher will only consume 1/4 as much fluid, and an acid of two strength or higher will consume no fluid.

### D - Integer
The amount of time, in ticks, that the recipe takes to complete. This should be a multiple of 4.

Like the fluid consumption above, an acid one strength higher will complete the craft in 1/4 the time listed, and an acid of two strength higher or more will complete the craft in one tick.

### E & F - Item Slug & Integer
What item (eg: minecraft:dirt) is consumed by the recipe. The Count parameter is optional, leaving it at 1 will have the same result as deleting it.

### G & H - Item Slug & Integer
What item (eg: minecraft:dirt) gets created at the end of the recipe process. The Count parameter is optional, leaving it at 1 will have the same result as deleting it.

This parameter pair is **optional**. If the recipe does not have a result item, just delete this line.

### I & J - Item Slug & Integer
What fluid (eg: minecraft:water) gets created at the end of the recipe process. The Count parameter is required.

This parameter pair is **optional**. If the recipe does not have a result fluid, just delete this line.

### K - Item Slug
What item (eg: minecraft:dirt) is displayed if the recipe is added to a codex entry. This parameter is mandatory if you don't have a result item.

If the recipe does have a result item already, just delete this line.

***

### Description
These recipes handle soaking an item in a fluid (usually an acid) to create a new item, a new fluid, or both.

<img width="670" height="894" alt="image" src="https://github.com/user-attachments/assets/eb27a120-e080-4057-809d-4ffa05b99110" />



