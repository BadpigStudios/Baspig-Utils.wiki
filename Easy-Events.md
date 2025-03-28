## Block Events

### nextBlockIs
It returns true if the mentioned block is detected in all directions.


```
BlockEvents.nextBlockIs(
        world, pos, 
        block);

```

### onBlockDestroyed
It needs a Block, Item, and Tag for the tool.

Also you can specify _drop_, _chance_, _amount_ and _minDrop_. And _randomDrops_ for dropping random amount of items between _amount_ and _minDrop_
```
BlockEvents.onBlockDestroyed(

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

## Item Events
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

## Item Events
### spawnItemOnEntityDeath
Similar arguments like "onBlockDestroyed"
```
EntityEvents.spawnItemOnEntityDeath(EntityType.CREEPER,
        Items.DIAMOND, rate, amount, randomDrops, minDrops);

///Example
EntityEvents.spawnItemOnEntityDeath(EntityType.CREEPER,
        Items.DIAMOND, 50, 2, true, 1);

```