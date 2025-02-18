### Template
```
{
  "type": "magichem:conjuration",
  "catalyst": "A",
  "materia": "B",
  "passive": {
    "item": "C",
    "count": D,
    "period": E
  },
  "supplied": {
    "item": "F",
    "count": G,
    "period": H,
    "charge_usage":I
  }
}
```

***

### A - Item Slug
The item (eg: `minecraft:dirt`) that's used to set the recipe. This must be unique or the result will always be the first recipe that gets registered. This catalyst item is not consumed.

### B - Item Slug (MagiChem Materia)
The materia item (eg: `magichem:admixture_whimsy`) that activates the supplied crafting output. This MUST be MagiChem materia or you'll never get the recipe to craft.

### C & D - Item Slug and Integer
What item gets generated when the Conjurer is _not_ being supplied with materia. Count is a mandatory parameter, if you want the recipe to only generate one item then set field D to 1.

### E - Integer
The amount of time, in ticks (1/20 of a second), the Conjurer takes to process while _not_ being supplied with Materia.

### F & G - Item Slug and Integer
What item gets generated when the Conjurer _is_ being supplied with materia. Count is a mandatory parameter, if you want the recipe to only generate one item then set field G to 1.

### H - Integer
The amount of time, in ticks (1/20 of a second), the Conjurer takes to process while being supplied with Materia.

### I - Integer
The amount of "charge" used per craft while in Supplied mode. With default configs, each dram of Materia inserted is 4 points of charge into the Conjurer's gauge, which has a capacity of 100.

***

### Description
These recipes allow the Conjurer to use a catalyst item to generate one of two items (depending on if the Conjurer is being supplied with materia or not).

MagiChem uses the Conjurer to allow the player to create building blocks in large quantities, but that approach isn't mandatory. In fact, the catalyst, passive output item, and supplied output item don't even have to match (as seen in the example recipe below).

![image](https://github.com/user-attachments/assets/ded5f9a2-9f65-4add-a6e4-146cacb4dd5b)
