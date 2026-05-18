### Template
```
{
  "type": "magichem:conjuration",
  "catalyst": "yourmodidhere:youritemidhere",
  "materia": "magichem:admixture_something",
  "passive": {
    "item": "yourmodidhere:youritemidhere",
    "count": 1,
    "period": 200
  },
  "supplied": {
    "item": "yourmodidhere:youritemidhere",
    "count": 16,
    "period": 20,
    "charge_usage": 1
  }
}
```

***

`catalyst`: The item (eg: `minecraft:dirt`) that's used to set the recipe. This must be unique or the result will always be the first recipe that gets registered. This catalyst item is not consumed, nor does it have to match either of the result item paths; you could have a Zombie Head as a catalyst that conjures Rotten Flesh when unsupplied or Bones when supplied, for example.

`materia`: The materia item (eg: `magichem:admixture_whimsy`) that activates the supplied crafting output. This MUST be MagiChem materia or you'll never get the recipe to craft.

`passive/item` & `passive/count`: What item gets generated when the Conjurer is _not_ being supplied with materia. Count is a mandatory parameter, if you want the recipe to only generate one item then set field D to 1.

`passive/period`: The amount of time, in ticks (1/20 of a second), the Conjurer takes to process while _not_ being supplied with Materia.

`supplied/item` & `supplied/count`: What item gets generated when the Conjurer _is_ being supplied with materia. Count is a mandatory parameter, if you want the recipe to only generate one item then set field G to 1.

`supplied/period`: The amount of time, in ticks (1/20 of a second), the Conjurer takes to process while being supplied with Materia.

`supplied/charge_usage`: The amount of "charge" used per craft while in Supplied mode. With default configs, each dram of Materia inserted is 4 points of charge into the Conjurer's gauge, which has a capacity of 100.

***

### Description
These recipes allow the Conjurer to use a catalyst item to generate one of two items (depending on if the Conjurer is being supplied with materia or not).

MagiChem uses the Conjurer to allow the player to create building blocks in large quantities, but that approach isn't mandatory. In fact, the catalyst, passive output item, and supplied output item don't even have to match (as seen in the example recipe below).

![image](https://github.com/user-attachments/assets/ded5f9a2-9f65-4add-a6e4-146cacb4dd5b)
