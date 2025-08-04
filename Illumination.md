### Template
```
{
  "type": "magichem:illumination",
  "input": A,
  "lumins": {
    "type": B,
    "minutes": C
  },
  "result": {
    "item": D,
    "count": E
  }
}
```

***

### A - Item Slug
What item (eg: `minecraft:dirt`) is used as an input. Illumination recipes can only transform single items, there is no count parameter.

### B - Integer
What type of Lumins are used.

* 1 - Solar
* 2 - Lunar
* 3 - Sidereal

If you have an item that can have different craft results depending on the type of Lumins it receives, make a separate recipe file for each output.

### C - Integer
The amount of time, in minutes, that it takes to perform the craft.

### D & E - Item Slug
What item (eg: `minecraft:dirt`) gets created at the end of the recipe process.

***

### Description
These recipes allow the Astral Observer to infuse the lights of the heavens into an item to create something new. Illuminations take a long time; their primary purpose is reinforcing the maturation/fermentation themes of creating the Yellowed Wisdom Stone.

<img width="666" height="885" alt="image" src="https://github.com/user-attachments/assets/36c106be-6055-47aa-a7de-e0d6b918f84c" />


