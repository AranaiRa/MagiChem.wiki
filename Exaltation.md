### Template
```
{
  "type": "magichem:exaltation",
  "tier": 3,
  "result": { "item": "yourmodidhere:youritemidhere", "count": 1 },
  "items": { "type": "yourmodidhere:youritemidhere", "required": 1},
  "eldrin": { "type": 63, "required": 1},
  "materia": { "type": "magichem:admixture_something", "required": 1},
  "slurry": 1
}
```

***

`tier`: What tier this recipe becomes selectable in the Aggregator's recipe picker. Obviously, this must be a number between 1 and 5, you cannot enable tier 0 Sublimation recipes. Sublimation recipes should generally be set to no lower than Tier 2, as the Aggregator is not craftable at Tier 1.

`result/item`: What item is created by the recipe.

`result/count`: How many items are created by the recipe. This is a mandatory parameter, if only a single recipe is created then enter 1.

`items/type`: What item is required for the recipe. 

`items/required`: How many items are required to complete the craft. You cannot assign a number less than 1 or higher than unsigned integer maximum (2,147,483,647).

`eldrin/type`: What types of Eldrin power are required for the recipe. This is an integer value that uses the following keywords. If your recipe uses more than one affinity, just add the two numbers together (for example, if an item uses both Fire and Arcane power, that would be 48 because Fire is 16 and Arcane is 32). You cannot assign a value greater than 63 or less than 1 or the game will crash.
* [1] Ender
* [2] Earth
* [4] Water
* [8] Air
* [16] Fire
* [32] Arcane

`eldrin/required`: How much Eldrin power is required to complete the craft. If your recipe uses multiple types of Eldrin power this is the amount required of each type individually, not in total. You cannot assign a number less than 1 or higher than unsigned integer maximum (2,147,483,647).

`materia/type`: What type of materia is required for the recipe. 

`materia/required`: How many drams of materia are required to complete the craft. You cannot assign a number less than 1 or higher than unsigned integer maximum (2,147,483,647).

`slurry`: How much Academic Slurry, in mB, is required to complete the craft. You cannot assign a number less than 1 or higher than unsigned integer maximum (2,147,483,647).

***

### Description
These recipes some combination of items, materia, Eldrin power, and experience (in the form of Academic Slurry) into a new item on the Prime Aggregator. Of note, Exaltation recipes support very large numbers, making them ideal for very large projects to work towards over time for expert packs.

![image](https://github.com/user-attachments/assets/b5369cda-fae4-4d15-8512-1bcceab4df29)


