# Block Events
Some events need to be instanciated first 
``` 
BlockEvents blockEvents = new BlockEvents(MOD_ID, "my_reference_string"); 
```
That events have "- Instance".
And others just call as static methods.

### deleteEvent - Instance
It will delete an specific event related to your Mod ID, Reference ID and Block.
```
BlockEvents blockEvents = new BlockEvents(MOD_ID, "my_reference_string"); 

blockEvents2.addEntityOnBreak(Blocks.AMETHYST_BLOCK, EntityType.BLAZE, ExtraItemTags.NO_TOOL_LEVEL); //Register the event

blockEvents.deleteEvent(Blocks.AMETHYST_BLOCK, BlockEvents.RemoveEvent.AddEntityOnBreak); //Deletes the specific event
```
### playSoundOnBreak - Instance
The sound to play when the block is destroyed
```
blockEvents.playSoundOnBreak(
    Blocks.DIAMOND_BLOCK, 
    SoundEvents.UI_BUTTON_CLICK.value(), 
    SoundCategory.BLOCKS,
    ExtraItemTags.NO_TOOL_LEVEL, 
    100f,  //Rate
    1);   //Volume
```

### addEntityOnBreak
This adds an entity when a block is broken.
```
blockEvents.addEntityOnBreak(
    Blocks.GRASS_BLOCK, 
    EntityType.ARROW, 
    ExtraItemTags.WOODEN_SHOVEL_TOOL_LEVEL, //Item tag
    50, // optional change to add the entities, by default 100%
    2); // optiona  amount of entities, by default 1
```

### explodeOnBreak - Instance
```
blockEvents.explodeOnBreak(Blocks.GRASS_BLOCK, 5.0F, ExtraItemTags.NO_TOOL_LEVEL);
```

### spawnParticles
It spawn a cube of particles around the block with a custom velocity and direction.
```
BlockEvents.spawnParticles(
    world,                          // World where the particles will spawn
    ParticleTypes.FLAME,            // Type of particle to add
    position,                       // Block position of the center of the particles or the block
    10,                             // Amount of particles per tick to spawn
    2,                              // Size of the particle area, (.9... or less for inside the block, 1.1... or more for outside the block)
    ParticleVelocityType.DOWNWARD,  // It is the velocity type, you must select which velocity and direction you want, 
                                       also you can put a custom velocity, if no custom selected the velocity parameter will be ignored.
    0,  //X custom velocity             
    0,  //Y custom velocity
    0); //Z custom velocity
                               
```

### spawnParticles
It spawn a cube of particles around the block.
```
BlockEvents.spawnParticles(
    world,                  // World where the particles will spawn
    ParticleTypes.FLAME,    // Type of particle to add
    position,               // Block position of the center of the particles or the block
    10,                     // Amount of particles per tick to spawn
    2);                     // Size of the particle area, 
                               (.9... or less for inside the block, 1.1... or more for outside the block)
```

### spawnShapeParticles
It creates a shape around the given block position.

There is a list of shapes compatible with it:
```
CUBE,
CUBE_OUTLINE,

SQUARE,
SQUARE_OUTLINE,

CIRCLE,
CIRCLE_OUTLINE,

CYLINDER,
CYLINDER_OUTLINE,

SPHERE,
SPHERE_OUTLINE
```

```
ParticleSettings particleSettings =
    new ParticleSettings(
        ParticleTypes.FLAME,        // Particle effect.
        position,                   // Block position.
        ShapeType.CYLINDER_OUTLINE, // Shape of the particles.
        400,                        // Amount of particles per tick.
        2,                          // Radius of the shape.
        1,                          // Height of the shape, only affects CYLINDER and CYLINDER_OUTLINE, "can be omitted".
        new Offset(                 // Offset of the shape, more to the right? or down? You decide, "can be omitted".
            0,   //X
            0,   //Y
            0)); //Z

BlockEvents.spawnShapeParticles(world, particleSettings);
```
"can be omitted". It means that the call will work without these parameters and still work if only want one of both.

Also you can call it all together in one line.
```
BlockEvents.spawnShapeParticles(world, new ParticleSettings(ParticleTypes.FLAME, position, ShapeType.CYLINDER_OUTLINE, 400, 2, 1, new Offset(0, 0, 0)));
```

### nextBlockIsExcept
It returns true if the mentioned block isn't detected in all directions. Also it have an Direction parameter.

```
BlockEvents.nextBlockIsExcept(
        world, pos, 
        block, Direction.DOWN); //Direcion is optional

```

### nextBlockIs
It returns true if the mentioned block is detected in all directions. Also it have an Direction parameter.

```
BlockEvents.nextBlockIs(
        world, pos, 
        block, Direction.DOWN); //Direcion is optional

```

### onBlockDestroyed - Instance
It needs a Block, Item, and Tag for the tool.

Also you can specify _drop_, _chance_, _amount_ and _minDrop_. And _randomDrops_ for dropping random amount of items between _amount_ and _minDrop_
```
blockEvents.onBlockDestroyed(

    /// Required arguments
    Blocks.BONE_BLOCK,
    Items.AMETHYST_BLOCK,
    ExtraItemTags.NO_TOOL_LEVEL,

    /// Optional arguments in order
    chance, amount, randomDrops, minDrops);

///Example

BlockEvents.onBlockDestroyed(
    Blocks.BONE_BLOCK,
    Items.BONE_MEAL,
    ExtraItemTags.NO_TOOL_LEVEL,
    100, 3, true, 1);
```

### explode
This is a simple function to explode at a specific position.

Only the first 3 arguments are fully required 
```
BlockEvents.explode(
    world, 
    pos, 
    explosionPower, 
    createFire, replaceSourceBlockWithAir, 
    World.ExplosionSourceType.BLOCK);
```
It also have free x,y,z positions
```
BlockEvents.explode(
    world,
    pos.getX(),pos.getY(),pos.getZ(),
    explosionPower,
    createFire, replaceSourceBlockWithAir,
    World.ExplosionSourceType.BLOCK);
```

### explodeOnBreak - Instance
This creates and explotion when a block is broken.

```
BlockEvents.explodeOnBreak (
    world, 
    pos, 
    explosionPower, 
    createFire);
```

### isRaining
It checks some world conditions to determine if its raining on the block
```
///Example variable declaration
boolean set_slippery_ground = 
    BlockEvents.isRaining(world, pos);
```
Also, it checks if the 3 conditions match as you argument
```
boolean set_slippery_ground =
    BlockEvents.isRaining(world, pos, 
    isRaining, 
    skyVisible, 
    biomeHasPrecipitation);

///Example
boolean set_slippery_ground =
    BlockEvents.isRaining(world, pos, 
    true, 
    true, 
    false);
///In this case, set_slippery_ground will be true if the 3 conditions are 
///the same in the world and block pos
```

# Item Events
### createWorldItem
```
ItemEvents.createWorldItem(
    world, //World where the entity will be created
    pos, //Entity position
    Items.BELL.getDefaultStack()); //Item to spawn, as ItemStack
```

### removeItemInHand
```
ItemEvents.removeItemHand(
        player, //Player to remove the item
        hand); //It will remove any item by 1
```
Also it can remove more than 1 item
```
ItemEvents.removeItemInHand(
        player,
        hand,
        (byte) 64); //As "byte" you can remove the entire stack
```

# Entity Events

Entity events also can be instantiated and has own static events

### spawnItemOnEntityDeath - Instance
Similar arguments like "onBlockDestroyed"
```
EntityEvents.spawnItemOnEntityDeath(EntityType.CREEPER,
        Items.DIAMOND, rate, amount, randomDrops, minDrops);

///Example
EntityEvents.spawnItemOnEntityDeath(EntityType.CREEPER,
        Items.DIAMOND, 50, 2, true, 1);

```

### spawnEntityOnDeath
```
entityEvents.spawnEntityOnDeath(EntityType.SPIDER, //Entity that dies
        EntityType.CREPPER, //Entity to spawn
        100, //Chance to spawn the new entity
        5, //Amount of entities
        true, //If true, randomly spawn between the previous amount to cero or the next argument
        2);// min amount of entities to spawn
```