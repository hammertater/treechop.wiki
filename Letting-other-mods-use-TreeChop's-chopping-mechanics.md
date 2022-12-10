# Using tags
Some basic compatibility can be accomplished using block tags. Using the default TreeChop configuration settings, any blocks that have the `#minecraft:logs` or `#treechop:choppables` tags should be choppable. Similarly, any blocks that have the `#minecraft:leaves` or `#treechop:leaves_like` tags will be automatically destroyed when felling a tree. The `#treechop:choppables` and `#treechop:leaves_like` tags are for blocks that should be choppable (or considered leaves) but don't necessarily belong in `#minecraft:logs` or `#minecraft:leaves`.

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

Changes to blocks or items via the API will override the settings specified in `config/treechop-common.toml`. For example, if a user tries to blacklist a block from being choppable, it will still be choppable if it was marked as such using the API. So, use with caution, and only for things that can't be accomplished using block/item tags (see previous section).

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

### Example 1: change a block's chopped texture

Let's create a handler that changes the chopped texture for the `minecraft:mushroom_stem` block. Normally, when a block is chopped, TreeChop tries to look up a stripped version of the block, then uses textures from the model for that blockstate. So, to change the chopped texture for a block, we can point TreeChop to a different stripped blockstate using the `IStrippableBlock` interface. Let's point it to `minecraft:gold_block`:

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
    api.registerChoppableBlockBehavior(Blocks.MUSHROOM_STEM, new MushroomStemHandler()));
}
```

And now mushrooms look like gold blocks when chopped:

![image](https://user-images.githubusercontent.com/74752031/206829675-4cfac072-afcf-4cca-9820-b821c08b6a64.png)


UNDER CONSTRUCTION