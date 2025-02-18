### Template
```
{
  "type": "magichem:info_panel",
  "output": "A",
  "info": "C"
}
```

***

### A - Item Slug
The item (eg: `minecraft:dirt`) that you want to show the info panel when clicked in JEI. The item for an Info Panel recipe is set as both an output and an input, so the recipe type will show up regardless of whether the player uses U/right click or R/left click.

### B - Translation Key
The translation key that you want to point to. This does mean that you need a resource pack to go along with any info panel keys. Word wrapping is handled automatically.

If you want to include a line break, due to a quirk in the parser you'll need to surround both sides of the \n with a space. To give an example, `line one! \n line two?` will display correctly, but `line one!\nline two?` will not.

***

### Description
These recipes simply display an item and a translated set of text to go along with it when the player clicks on the item in JEI. Nothing is actually crafted, it's just a way to explain how to get things that don't have a conventional recipe (For a MagiChem example, Vinteum Crystal Shards. For an MnA example, Vellum).

![image](https://github.com/user-attachments/assets/7db2aa6b-098c-4bb5-af01-e5c433725d89)