### Maven
```gradle
repositories {
    maven { url "https://maven.blamejared.com/" }
}
```

### Artifact
```gradle
dependencies {
    // common
    modImplementation "com.almostunified.mods:almostunified-common:<version>"
    // fabric
    modImplementation "com.almostunified.mods:almostunified-fabric:<version>"
    // forge
    modImplementation "com.almostunified.mods:almostunified-forge:<version>"
}
```
