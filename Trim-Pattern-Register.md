## The library simplifies how the trim desing is register, but NOT how the ITEM is register

🔧 This is how you must declare your item, replacing NAME by your trim name (The full var name can be shorter):
```
public static final Item NAME_ARMOR_TRIM_SMITHING_TEMPLATE = register(
       SmithingTemplateItem::of, //Setting of the item type
       new Item.Settings()
               .rarity(Rarity.UNCOMMON) //Example property of the item, as you know you can add that from here
               .registryKey(RegistryKey.of(
                    Registries.ITEM.getKey(), 
                    Identifier.of(YOUR_MOD_ID, 
                                  "name_armor_trim_smithing_template")))); //Name of the item, for the model, recipe and trim identification
```
🔧 I recommend to use this register and id method:
```
private static Item register(Function<Item.Settings, Item> factory, Item.Settings settings) {
    return factory.apply(settings);
}

private static Identifier id(String name) {
    return Identifier.of(M_ID, name);
}
```
🔧 This is what you need to call from your mod main class of any of its type(ModInitalizer)
```
public static void registerModItems() {
    MoreAmorTrimsInit.LOGGER.info("📦 Registering Mod Items...");
    Registry.register(Registries.ITEM, id("name_armor_trim_smithing_template"), NAME_ARMOR_TRIM_SMITHING_TEMPLATE );
}
```
### 🔧 This is how you must register the pattern AFTER regiter the base item
```
new TrimPattern(MOD_ID, "ender", ModItems.EXAMPLE_ITEM);
```

### Now we need to add the resources.
Create a ```minecraft/atlases/``` folders and ```armor_trims.json``` file inside your assets folder. 

You need to put this inside the file, you need two textures per each pattern and if you have extra materials, put they in there
```
{
  "replace": false,
  "sources": [
    {
      "type": "paletted_permutations",
      "textures": [

        "your_mod:trims/entity/humanoid/name",
        "your_mod:trims/entity/humanoid_leggings/name",

      ],
      "palette_key": "trims/color_palettes/trim_palette",
      "permutations": {
        "quartz": "trims/color_palettes/quartz",
        "iron": "trims/color_palettes/iron",
        "gold": "trims/color_palettes/gold",
        "diamond": "trims/color_palettes/diamond",
        "netherite": "trims/color_palettes/netherite",
        "redstone": "trims/color_palettes/redstone",
        "copper": "trims/color_palettes/copper",
        "emerald": "trims/color_palettes/emerald",
        "lapis": "trims/color_palettes/lapis",
        "amethyst": "trims/color_palettes/amethyst",
        "iron_darker": "trims/color_palettes/iron_darker",
        "gold_darker": "trims/color_palettes/gold_darker",
        "diamond_darker": "trims/color_palettes/diamond_darker",
        "netherite_darker": "trims/color_palettes/netherite_darker",
        "resin": "trims/color_palettes/resin"
      }
    }
  ]
}

```

Now create a two folder as it says in the previus code ```your_mod:trims/entity/humanoid/``` and ```your_mod:trims/entity/humanoid/```

To both folders put the respective files, they need the same name, let's take a minecraft's default pattern as example:

humanoid:
![bolt](https://media.discordapp.net/attachments/1369125112766398524/1369125641621999706/snout2.png?ex=681ab91e&is=6819679e&hm=eaeab739aa1b44ab659b9d23e7ea5591a481ebc72893282e29c81362c5b86246&=&format=webp&quality=lossless)

humanoid_leggings:
![bolt](https://media.discordapp.net/attachments/1369125112766398524/1369125641621999706/snout2.png?ex=681ab91e&is=6819679e&hm=eaeab739aa1b44ab659b9d23e7ea5591a481ebc72893282e29c81362c5b86246&=&format=webp&quality=lossless)

Next we need to create some more folders ```data/your_mod/trim_pattern/``` and put a json file with the name of you pattern ```name.json```

Inside this file you need to put:
```
{
  "asset_id": "your_mod:name", //change "name" to your pattern name
  "decal": false,
  "description": { //the translate key for the pattern
    "translate": "trim_pattern.more_armor_trims.storm_armor_trim_smithing_template"
  },
  "template_item": "your_mod:name_armor_trim_smithing_template" //id of the trim template base item
}

```
And for the last step you need to put both, item and pattern translate key in you lang file

```
"trim_pattern.more_armor_trims.storm": "Name Armor Trim"
"item.more_armor_trims.storm_armor_trim_smithing_template": "Name Armor Trim"
```

### ✅ Finally your pattern is registered

To add this to an Creative Inventory Tab you must see [Group Tab Register](https://github.com/BadpigStudios/Baspig-Utils/wiki/Group-Inventory-Tab-Register).
