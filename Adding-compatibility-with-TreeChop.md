# Using tags
Some basic compatibility can be accomplished using block tags. Using the default TreeChop configuration settings, any blocks that have the `#minecraft:logs` or `#treechop:choppables` tags should be choppable. Similarly, any blocks that have the `#minecraft:leaves` or `#treechop:leaves_like` tags will be automatically destroyed when felling a tree. The `#treechop:choppables` and `#treechop:leaves_like` tags are for blocks that should be choppable (or considered leaves) but don't necessarily belong in `#minecraft:logs` or `#minecraft:leaves`.

# Using loot tables

Under construction

# Using the API

The API enables more advanced control over chopping mechanics. All API-related classes are found in the `ht.treechop.api` package, and the source files are split across three locations:
- Shared (Fabric & Forge): https://github.com/hammertater/treechop/tree/main/shared/src/main/java/ht/treechop/api.
- Fabric only: https://github.com/hammertater/treechop/tree/main/fabric/src/main/java/ht/treechop/api
- Forge only: https://github.com/hammertater/treechop/tree/main/forge/src/main/java/ht/treechop/api

Most of the important stuff is in Shared. The Fabric- and Forge-specific bits of the API are primarily for adding event listeners.

## Option 1: get an API instance

The safest way to use the API is to first get a `TreeChopAPI` instance, which provides the following functionalities:
- Enable/disable chopping for specific blocks*
- Mark blocks as leaves (or not)*
- Enable/disable chopping for specific items*
- Register handlers for blocks and items to change chopping-related behaviors

Changes to blocks or items via the API will override the settings specified in `config/treechop-common.toml`. For example, if a user tries to blacklist a block from being choppable, it will still be choppable if it was marked as such using the API. So, use with caution, and only for things that can't be accomplished using block tags (see previous section).

The methods provided by `TreeChopAPI` are documented [in the source code](https://github.com/hammertater/treechop/blob/main/shared/src/main/java/ht/treechop/api/TreeChopAPI.java).

### Forge

With Forge, an API instance can be retrieved using the `InterModEnqueueEvent`:

```java
static TreeChopAPI api = null;

@SubscribeEvent
public static void enqueueIMC(InterModEnqueueEvent event) {
    InterModComms.sendTo("treechop", "getTreeChopAPI", () -> (Consumer<TreeChopAPI>) response -> {
        api = response;
    });
}
```

### Fabric

With Fabric, an API instance can be retrieved using the `"treechop:api_provider"` in the shared object store:

```java
TreeChopAPI api = null;

FabricLoader.getInstance().getObjectShare().whenAvailable("treechop:api_provider", (key, value) -> {
    if (value instanceof ITreeChopAPIProvider provider) {
        api = provider.get("your_mod_id");
    }
});
```

### Example 1: make a block choppable

As mentioned earlier, simply marking a block as "choppable" should be done using block tags. The advantage of using the API is that changes can be made at runtime. Still, avoid doing this unless absolutely necessary. Note that TreeChop does not sync these changes between clients and servers.

```java
public static void makePlanksChoppable(TreeChopAPI api) {
    api.overrideChoppableBlock(Blocks.OAK_PLANKS, true);
}
```

### Example 2: change a block's chopped texture

Normally, when a block is chopped, TreeChop tries to look up a stripped version of the block, then uses textures from the model assigned to the stripped blockstate. So, to change the chopped texture for a block, we can point TreeChop to a different stripped blockstate using the `IStrippableBlock` interface. Let's create a handler that changes the chopped texture for the `minecraft:mushroom_stem` block to look like `minecraft:gold_block`:

```java
public class MushroomStemHandler implements ht.treechop.api.IStrippableBlock{
    @Override
    public BlockState getStrippedState(BlockGetter level, BlockPos pos, BlockState blockState) {
        return Blocks.GOLD_BLOCK.defaultBlockState();
    }
}
```

and use a `TreeChopAPI` to register the handler:

```java
public static void registerMushroomStemHandler(TreeChopAPI api) {
    api.registerChoppableBlockBehavior(Blocks.MUSHROOM_STEM, new MushroomStemHandler());
}
```

And now mushrooms look like gold blocks when chopped:

![image](https://user-images.githubusercontent.com/74752031/206829675-4cfac072-afcf-4cca-9820-b821c08b6a64.png)

### Example 3: change a block's chopped radius

Some mods add logs that are slimmer than full-size blocks. If slim block are treated like normal logs, the chopped block will start *bigger* than the original block. To fix this, use the `ISimpleChoppableBlock` interface, which provides default implementations for many of the block-related interfaces in the API. Override the `getRadius` method to return the radius of the slim log (for reference, full blocks have radius 8, and each chop reduces the radius by 1). Note that this has some implications on how many chops a tree will take to fell, [as documented in the source code](https://github.com/hammertater/treechop/blob/main/shared/src/main/java/ht/treechop/api/ISimpleChoppableBlock.java).

```java
public class SlimLogHandler implements ISimpleChoppableBlock {
    @Override
    public int getRadius(BlockGetter level, BlockPos blockPos, BlockState blockState) {
        return 5;
    }
}
```

As before, use a `TreeChopAPI` to register the handler:

```java
public static void registerMushroomStemHandler(TreeChopAPI api) {
    api.registerChoppableBlockBehavior(MyBlocks.SLIM_LOG, new SlimLogHandler());
}
```

### Example 4: make an item chop twice as fast

The `IChoppingItem` can be used to change when an item can be used to chop (maybe it only chops when powered), and how many chops it performs when breaking a block (the default is 1). Let's make `minecraft:diamond_axe` perform 2 chops instead of 1:

```java
public class SuperAxeHandler implements IChoppingItem {
    @Override
    public boolean canChop(Player player, ItemStack tool, Level level, BlockPos pos, BlockState target) {
        return true; // Always allow chopping
    }

    @Override
    public int getNumChops(ItemStack tool, BlockState target) {
        return 2; // When breaking a block, add 2 chops instead of 1
    }
```

A `TreeChopAPI` can register the handler:

```java
public static void registerSuperAxe(TreeChopAPI api) {
    api.registerChoppingItemBehavior(Items.DIAMOND_AXE, new SuperAxeHandler());
}
```

## Option 2: implement TreeChop interfaces in Block and Item classes (via mixins)

Instead of using handlers, classes that extend Block or Item can implement TreeChop interfaces directly. This can be useful when you want all blocks (or items) of a certain class to have special behaviors, but don't know the list of block (or item) IDs that use that class (for example, when a block class is defined in a library for use by other mods). To avoid creating a required dependency on TreeChop, interfaces can be implemented using [mixins](https://github.com/SpongePowered/Mixin/wiki/). For example:

```java
@Mixin(SomeLogBlock.class)
public class SomeLogBlockMixin implements ISimpleChoppableBlock {
    @Override
    public int getRadius(BlockGetter level, BlockPos blockPos, BlockState blockState) {
        return 5;
    }
}
```