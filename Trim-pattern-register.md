## The library simplifies how the trim desing is register, but NOT how the ITEM is register

🔧 This is how you must declare your item, replacing NAME by your trim name (The full constant name can be shorter):
```
public static final Item NAME_ARMOR_TRIM_SMITHING_TEMPLATE = register(
       SmithingTemplateItem::of, //Setting of the item type
       new Item.Settings()
               .rarity(Rarity.UNCOMMON) //Example propertie of the item, as you know you can add that from here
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
new TrimPattern(MOD_ID, "ender", ModItems.EXAMPLE_ITEM, false);
```
### ✅ Finally your pattern is registered

To add this to an Creative Inventory Tab you must see [Group Tab Register](https://github.com/BadpigStudios/Baspig-Utils/wiki/Group-Inventory-Tab-Register).
