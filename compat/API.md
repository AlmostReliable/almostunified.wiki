### Maven
Every release of this project is built and published to the [BlameJared] maven.

```groovy
repositories {
    maven {
        url = 'https://maven.blamejared.com'
        name = 'BlameJared Maven'
    }
}
```

### Common [![Maven][maven_common_badge]][maven_common_link]
```groovy
dependencies {
    modApi("com.almostreliable.mods:almostunified-common:<version>")
}
```

### Fabric [![Maven][maven_fabric_badge]][maven_fabric_link]
```groovy
dependencies {
    modApi("com.almostreliable.mods:almostunified-fabric:<version>")
}
```

### Forge [![Maven][maven_forge_badge]][maven_forge_link]
```groovy
dependencies {
    compileOnly(fg.deobf("com.almostreliable.mods:almostunified-forge:<version>"))
}
```

### Create a simple adapter
```java
public class AlmostUnifiedAdapter {
    public static boolean isLoaded() {
        // For Forge:
        return ModList.get().isLoaded("almostunified");
        
        // For Fabric:
        return FabricLoader.getInstance().isModLoaded("almostunified");
    }

    @Nullable
    public static Item getPreferredItemForTag(TagKey<Item> tag) {
        if (isLoaded()) {
            return Adapter.getPreferredItemForTag(tag);
        }

        // Default behavior when AU is not loaded. 
        // This example code will just use the first item in the tag.
        return Registry.ITEM.getTag(tag)
                .map(HolderSet.ListBacked::stream)
                .flatMap(Stream::findFirst)
                .map(Holder::value)
                .orElse(null);
    }

    private static class Adapter {
        
        @Nullable
        public static Item getPreferredItemForTag(TagKey<Item> tag) {
            return AlmostUnifiedLookup.INSTANCE.getPreferredItemForTag(tag);
        }
    }
}
```

For other methods that can be used inside your custom integration, see the rest of [the lookup interface](https://github.com/AlmostReliable/almostunified/blob/1.19.2/Common/src/main/java/com/almostreliable/unified/api/AlmostUnifiedLookup.java).

<!-- Links -->
[blamejared]: https://maven.blamejared.com
[maven_common_badge]: https://img.shields.io/maven-metadata/v?color=C71A36&label=Latest%20version&logo=Latest%20version&metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fcom%2Falmostreliable%2Fmods%2Falmostunified-common%2Fmaven-metadata.xml&style=flat-square
[maven_common_link]: https://maven.blamejared.com/com/almostreliable/mods/almostunified-common/
[maven_fabric_badge]: https://img.shields.io/maven-metadata/v?color=C71A36&label=Latest%20version&logo=Latest%20version&metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fcom%2Falmostreliable%2Fmods%2Falmostunified-fabric%2Fmaven-metadata.xml&style=flat-square
[maven_fabric_link]: https://maven.blamejared.com/com/almostreliable/mods/almostunified-fabric/
[maven_forge_badge]: https://img.shields.io/maven-metadata/v?color=C71A36&label=Latest%20version&logo=Latest%20version&metadataUrl=https%3A%2F%2Fmaven.blamejared.com%2Fcom%2Falmostreliable%2Fmods%2Falmostunified-forge%2Fmaven-metadata.xml&style=flat-square
[maven_forge_link]: https://maven.blamejared.com/com/almostreliable/mods/almostunified-forge/
