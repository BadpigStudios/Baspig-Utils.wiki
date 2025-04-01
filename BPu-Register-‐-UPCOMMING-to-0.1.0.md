## "BPuRegister" is a easier way to registrate and create your stuff.

With this class you can create Item and Blocks in a easier way.

There is a list of what stuff can be registered:
 - Blocks
 - Items
 - Entities-BETA

First, create your class. ModItems in this case.

Write a constructor of your class, call the super class, give it your mod Id and override the "registerThis()" method of the extended superclass.
```
public class ModItems extends RegisterExecuter{
    public ModItems() {
        super("your mod Id");
    }

    @Override
    public void registerThis() {}
} 
```
You can put your log message in there or simply leave it empty.

Then, put your items into the class, not the register method.
```
public static final Item COPPER_NUGGET = BPuRegister.item("copper_nugget")
            .register();

// Item with custom properties
public static final Item SPECIAL_ITEM = BPuRegister.item("special_item")
            .maxCount(16)
            .fireproof()
            .register();
```

Also you can put more advanced settings
```
// Weapon with durability
    public static final Item BRONZE_SWORD = BPuRegister.item("bronze_sword")
            .maxDamage(250)
            .register(SwordItem::new);  // Assumes appropriate SwordItem constructor

// Food item
public static final Item APPLE_PIE = BPuRegister.item("apple_pie")
            .settings(new Item.Settings().food(new FoodComponent.Builder()
                    .nutrition(6)
                    .saturationModifier(0.8f)
                    .build()))
            .register();
```
And to finish your need to put this into your "onInitialize" method.
```
RegisterExecuter.register("your mod Id", ModItems.class); //<- This per every class of objects you have
RegisterExecuter.register("your mod Id", ModBlocks.class);

RegisterExecuter.initializeAll("your mod Id"); // And here we initialize the registration process.
```

There are some extra examples:
```
public static final Block CUSTOM_BLOCK = BPuRegister.block("yourModId","custom_block")
            .settings(AbstractBlock.Settings.create().strength(2.0f, 3.0f))
            .requiresTool()
            .sounds(BlockSoundGroup.WOOD)
            .withItem(new Item.Settings().maxCount(16))
            .register();

public static final EntityType<MyEntity> CUSTOM_ENTITY = BPuRegister.entity(Baspig_utils.MOD_ID, "custom_entity", MyEntity::new, 0.6f, 1.8f)
            .spawnGroup(SpawnGroup.CREATURE)
            .fireImmune()
            .trackRangeBlocks(80)
            .trackedUpdateRate(3)
            .register();
```

