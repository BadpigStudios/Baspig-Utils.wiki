## The library simplifies how the trim desing is register, but NOT how the ITEM is register

🔧 This is how you must declare your item, replacing NAME by your trim name:
```
public static final Item NAME_ARMOR_TRIM_SMITHING_TEMPLATE = 
    new TrimPattern.ItemRegistry().create(
        new Item.Settings(), 
        Identifier.of(MOD_ID, "custom_item"
    )
);
```

### 🔧 This is how you must register the pattern AFTER regiter the base item
```
TrimPattern.addTrimPattern(
    Identifier.of(MOD_ID, "custom_pattern"), 
    NAME_ARMOR_TRIM_SMITHING_TEMPLATE
);
```

### Now we need to add the resources.
Create a ```minecraft/atlases/``` folders and ```armor_trims.json``` file inside your assets folder. 

You need to put this inside the file, you need two textures per each pattern and if you have extra materials, put they in there
```
{
  "replace": false,
  "sources": [
    {
      "type": "minecraft:paletted_permutations",
      "palette_key": "minecraft:trims/color_palettes/trim_palette",
      "permutations": {
        "amethyst": "minecraft:trims/color_palettes/amethyst",
        "copper": "minecraft:trims/color_palettes/copper",
        "diamond": "minecraft:trims/color_palettes/diamond",
        "diamond_darker": "minecraft:trims/color_palettes/diamond_darker",
        "emerald": "minecraft:trims/color_palettes/emerald",
        "gold": "minecraft:trims/color_palettes/gold",
        "gold_darker": "minecraft:trims/color_palettes/gold_darker",
        "iron": "minecraft:trims/color_palettes/iron",
        "iron_darker": "minecraft:trims/color_palettes/iron_darker",
        "lapis": "minecraft:trims/color_palettes/lapis",
        "netherite": "minecraft:trims/color_palettes/netherite",
        "netherite_darker": "minecraft:trims/color_palettes/netherite_darker",
        "quartz": "minecraft:trims/color_palettes/quartz",
        "redstone": "minecraft:trims/color_palettes/redstone",
        "resin": "minecraft:trims/color_palettes/resin"
      },
      "textures": [
        "baspig_utils:trims/entity/humanoid/custom_template",
        "baspig_utils:trims/entity/humanoid_leggings/custom_template"
      ]
    }
  ]
}

```

Now create a two folder as it says in the previus code ```your_mod:trims/entity/humanoid/``` and ```your_mod:trims/entity/humanoid_leggings/```

To both folders put the respective files, they need the same name, let's take a minecraft's default pattern as example:

humanoid:
![bolt](https://media.discordapp.net/attachments/1369125112766398524/1369125641621999706/snout2.png?ex=681ab91e&is=6819679e&hm=eaeab739aa1b44ab659b9d23e7ea5591a481ebc72893282e29c81362c5b86246&=&format=webp&quality=lossless)

humanoid_leggings:
![bolt](https://media.discordapp.net/attachments/1369125112766398524/1369125641621999706/snout2.png?ex=681ab91e&is=6819679e&hm=eaeab739aa1b44ab659b9d23e7ea5591a481ebc72893282e29c81362c5b86246&=&format=webp&quality=lossless)

Next we need to create some more folders ```data/your_mod/trim_pattern/``` and put a json file with the name of you pattern ```name.json```

Inside this file you need to put:
```
{
  "asset_id": "your_mod:name",
  "decal": false,
  "description": { //the translate key for the pattern
    "translate": 
        "trim_pattern.more_armor_trims.storm_armor_trim_smithing_template"
  }
}

```
And for the last step you need to put both, item and pattern translate key in you lang file

```
"trim_pattern.more_armor_trims.storm": "Name Armor Trim"
"item.more_armor_trims.storm_armor_trim_smithing_template": "Name Armor Trim"
```

### ✅ Finally your pattern is registered

To add this to an Creative Inventory Tab you must see [Group Tab Register](https://github.com/BadpigStudios/Baspig-Utils/wiki/Group-Inventory-Tab-Register).
