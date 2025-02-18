### Template
```
{
  "type": "magichem:coloration",
  "charge_usage": A,
  "crafting_time_multiplier": B,
  "valid_on_cauldron": C,
  "valid_on_variegator": D
  "colorless_default": {
    "item": "E"
  },
  "outputs": [
    {
      "color": "F",
      "item": "G"
    },
    {
      "color": "F",
      "item": "G"
    }
  ]
}
```

***

### A - Integer
The amount of "charge" used per craft by the Variegator. With default configs, dyes are 10 points of charge and Admixture of Color is 15 points of charge into the Variegator's gauges, which have a capacity of 600.

The Coloring Cauldron ignores this parameter.

### B - Float
A value multiplied against the craft time of the Variegator and Coloring Cauldron set in the server config. Leave this at 1.0 unless you want the craft to be faster (lower numbers) or slower (higher numbers).

### C & D - Booleans
Whether the recipe can be crafted in the Coloring Cauldron, on the Variegator, or both. You need to have at least one of these set to true or the recipe will be impossible to craft.

### E - Item Slug
The item (eg: `minecraft:dirt`) that counts as "colorless" for the recipe. Un-coloring operations can be performed on the Variegator if Admixture of Color is inserted, but cannot be performed in the Coloring Cauldron. Colorless items can still be inserted into and processed with a Coloring Cauldron into a colored item (for example, a blank MnA glyph into a colored MnA glyph).

If you don't want a colorless option, set it to the same item as any one of your colored options and the recipe panel won't display the colorless option. This parameter will be made optional in the future, but for now you have to use this workaround.

### F - String
What color the item in the block is using. Valid color strings are `red`, `orange`, `yellow`, `lime`, `green`, `cyan`, `light_blue`, `blue`, `purple`, `magenta`, `pink`, `brown`, `black`, `gray`, `light_gray`, and `white`.

You cannot use any color more than once in the same recipe.

### H - Item Slug
The item (eg: `minecraft:dirt`) that results when an operation of the color noted in the F parameter occurs.

***

### Description
These recipes allows the Coloring Cauldron and Variegator to recolor items, even items that aren't normally created by dyeing items.

You do not have to define a color/item pair for every color. If there's no block for that particular color it simply gets skipped.

![image](https://github.com/user-attachments/assets/21fd7b9a-db6f-436a-956b-958ffab34628)

