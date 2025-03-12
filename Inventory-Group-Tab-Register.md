#  This is the Implementation of an easier creative inventory register.

## Inventory Group Tab

You can call it from your main mod class and it don't need to be in the items class, make you sure you call it.
```
GroupTabRegister.create(YOU_MOD_ID, 
    "item_group.your_mod_id.important_item_tab", // put the same translate key in your lang file
    Items.ACACIA_PLANKS, //Display item of the tab

    List.of(Items.ACACIA_PLANKS.getDefaultStack(), //actual items into the tab
        Items.GOLD_BLOCK.getDefaultStack(),
        Items.DIAMOND.getDefaultStack(),
        Items.DEBUG_STICK.getDefaultStack()
    ), 
    (byte) 1); //Id of the tab. Important, each tab has its unique id per mod id.
```
