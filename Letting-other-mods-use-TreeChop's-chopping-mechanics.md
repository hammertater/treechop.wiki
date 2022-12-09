# Using tags
Some basic compatibility can be accomplished using block tags. Using the default TreeChop configuration settings, any blocks that have the `#minecraft:logs` or `#treechop:choppables` tags should be choppable. Similarly, any blocks that have the `#minecraft:leaves` or `#treechop:leaves_like` tags will be automatically destroyed when felling a tree. The `#treechop:choppables` and `#treechop:leaves_like` tags are for blocks that should be choppable (or considered leaves) but don't necessarily belong in `#minecraft:logs` or `#minecraft:leaves`.

# Using the API

The API enables more advanced control over chopping mechanics. All API-related classes are found in the `ht.treechop.api` package, and the source files are split across three locations:
- Shared (Fabric & Forge): https://github.com/hammertater/treechop/tree/main/shared/src/main/java/ht/treechop/api.
- Fabric only: https://github.com/hammertater/treechop/tree/main/fabric/src/main/java/ht/treechop/api
- Forge only: https://github.com/hammertater/treechop/tree/main/forge/src/main/java/ht/treechop/api

The safest way to use the API is to first get a `TreeChopAPI` instance, which provides a set of methods for interfacing with TreeChop.

## Getting an API instance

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

## Using the API instance

The methods provided by `TreeChopAPI` are described [in the source code](https://github.com/hammertater/treechop/blob/main/shared/src/main/java/ht/treechop/api/TreeChopAPI.java).

UNDER CONSTRUCTION