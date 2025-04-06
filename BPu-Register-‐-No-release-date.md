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
        super("your_mod_id");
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
RegisterExecuter.register("your_mod_id", ModItems.class); //<- This per every class of objects you have
RegisterExecuter.register("your_mod_id", ModBlocks.class);

RegisterExecuter.initializeAll("your mod Id"); // And here we initialize the registration process.
```

There are some extra examples:
```
public static final Block CUSTOM_BLOCK = BPuRegister.block("your_mod_id","custom_block")
            .settings(AbstractBlock.Settings.create().strength(2.0f, 3.0f))
            .requiresTool()
            .sounds(BlockSoundGroup.WOOD)
            .withItem(new Item.Settings().maxCount(16))
            .register();

```

## Entity - BETA
To register an custom entity you must do this.

1 - As before, create an general entities class.

```
public class ModEntities extends RegisterExecuter {
    public ModEntities (){
        super("your_mod_id");
    }

    /**
    * Here goes your entities 
    */

    @Override
    public void registerThis() {
        BP.LOG.info("Registering entities for {}...", "your_mod_id");
    }
}
```
2 - Then, let's setup your first entity.
```
public static final EntityType<YOUR_ENTITY_CLASS> CUSTOM_ENTITY = BPuRegister.entity("your_mod_id", "custom_entity", YOUR_ENTITY_CLASS::new, 0.6f, 1.8f)
    .spawnGroup(SpawnGroup.CREATURE)
    .attributes(YOUR_ENTITY_CLASS::createAttributes)
    .register();
```
There, the arguments (spawnGroup, attributes, register) are obligatory and "YOUR_ENTITY_CLASS" is the entity class.

3 - **Now you need to create a class for your entity.**

For example, here we have an entity that.

I recommend to extend your entity "PathAwareEntity", but there are some vanilla presets
 - MobEntity
 - PathAwareEntity
 - HostileEntity
 - WaterCreatureEntity
 - AnimalEntity
 - FishEntity
Also you can test minecraft entities, like: EndermanEntity, ZombieEntity, SheepEntity.
To use minecraft default entities you only need to copy the constructor

This is a too basic entity:
```
public class MyEntity extends PathAwareEntity { // In this line we extends the entity type
    public MyEntity(EntityType<? extends PathAwareEntity> entityType, World world) { // Also in this line we extends the entity type
        super(entityType, world);                                                     // make you sure both extends are the same
        this.setCustomNameVisible(false);
    }

    public static DefaultAttributeContainer.Builder createAttributes() {
        return LivingEntity.createLivingAttributes()
                .add(EntityAttributes.MAX_HEALTH, 20.0)
                .add(EntityAttributes.MOVEMENT_SPEED, 0.25)
                .add(EntityAttributes.ENTITY_INTERACTION_RANGE, 16.0)
                .add(EntityAttributes.FOLLOW_RANGE, 32.0)
                .add(EntityAttributes.ATTACK_DAMAGE, 2.0);
    }

    @Override
    public Arm getMainArm() {
        return Arm.RIGHT;
    }

    @Override
    protected void initGoals() {
        this.goalSelector.add(0, new SwimGoal(this));
        this.goalSelector.add(1, new WanderAroundFarGoal(this, 1.0));
        this.goalSelector.add(2, new LookAtEntityGoal(this, PlayerEntity.class, 8.0f));
        this.goalSelector.add(3, new MeleeAttackGoal(this, 1.2, false));
    }

    @Override
    protected void playStepSound(BlockPos pos, BlockState state) {
        this.playSound(SoundEvents.ENTITY_COW_STEP, 1.0f, 1.0f);
    }
}
```
And this for a Enderman like entity:
```
public class MyEntity extends EndermanEntity {

    public MyEntity(EntityType<? extends EndermanEntity> entityType, World world) {
        super(entityType, world);
    }

    public static DefaultAttributeContainer.Builder createAttributes() { //Copying enderman attributes
        return EndermanEntity.createEndermanAttributes();
    }
}
```
Also to make it work properly, you must define the attributes, copying the base entity attributes.

4 - Now you must create a custom renderer and model for the entity, if you try to spawn without it, the game will crash.
> [!IMPORTANT]
> **!!This feature still in dev, and you must create and Model, Renderer and a RenderState by your own!!**