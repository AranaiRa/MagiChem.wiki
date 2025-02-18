### Template
```
{
  "type": "magichem:anointing",
  "targetBlock": "A",
  "materia": "B",
  "chance": C,
  "result": "D"
}
```

***

### A - Item Slug
The block (eg: `minecraft:dirt`) to be targeted by the recipe.

### B - Item Slug (MagiChem Materia)
The materia type (eg: `magichem:admixture_whimsy`) consumed to attempt the recipe.

### C - Float
What chance out of 100.0 that the recipe is successful. Values over 100.0 have no additional effect and values 0.0 and below will result in a recipe that can never happen.

### D - Item Slug
The block (eg: `minecraft:dirt`) that results from the recipe. This MUST be a block, you cannot convert a block into an item with Anointing recipes at this time.

***

### Description
These recipes allow the player to smear a dram of Materia onto a block to transform it into another block. Some Anointing recipes don't work every time; ideal if you want the cost to be more than one unit of materia.

![image](https://github.com/user-attachments/assets/1c0cf54f-c933-4667-9663-e37853104131)

