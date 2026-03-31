This page explains how to include LevelingCore as a dependency in your Hytale plugin using Gradle and the AzureDoom Maven repository.

# Adding the Maven Repository

LevelingCore is hosted on the AzureDoom and HytaleModding Maven repositories.
Add the following repositories block to your build.gradle file:
```gradle
repositories {
    maven {
        name = "azuredoomMods"
        url = uri("https://maven.azuredoom.com/mods")
    }
    maven {
        name = "hytalemoddingReleases"
        url = uri("https://maven.hytalemodding.dev/releases")
    }
}
```

# Adding LevelingCore as a Dependency

Once the repository is added, include LevelingCore as a dependency:

```gradle
dependencies {
    implementation("com.azuredoom.levelingcore:LevelingCore:0.+")
}
```

Now in your mods/plugins `manifest.json` add `"levelingcore:LevelingCore": "*"` to either `Dependencies` to set as hard or `OptionalDependencies` if you are adding integration like so:

```json
{
    // rest of manifest.json
    "Dependencies": {
        "levelingcore:LevelingCore": "*"
    },
    "OptionalDependencies": {
        "levelingcore:LevelingCore": "*"
    },
    // rest of manifest.json
}
```

# Using the API

LevelingCore exposes its API through `LevelingCoreApi`.

Because LevelingCore may or may not be started correctly on the server, the API is accessed safely using Optional.

## Accessing the Level Service

To access the level service, call:
```java
LevelingCoreApi.getLevelServiceIfPresent().ifPresent(levelService -> {
    // Use the LevelService here
});
```

### Common Usage Examples

Below are some common operations you can perform using the LevelService.

#### Getting Player Level and XP
```java
LevelingCoreApi.getLevelServiceIfPresent().ifPresent(levelService -> {
    int level = levelService.getLevel(playerUUID);
    long xp = levelService.getXp(playerUUID);
});
```

#### Adding or Removing XP
```java
LevelingCoreApi.getLevelServiceIfPresent().ifPresent(levelService -> {
    levelService.addXp(playerUUID, 250);
    levelService.removeXp(playerUUID, 100);
});
```

XP changes automatically trigger:
- XP gain/loss events
- Level up/down events (if applicable)

#### Setting XP or Level Directly
```java
LevelingCoreApi.getLevelServiceIfPresent().ifPresent(levelService -> {
    levelService.setXp(playerUUID, 5000);
    levelService.setLevel(playerUUID, 10);
});
```
> ⚠️ Levels are clamped to a minimum of 1.

#### Adding or Removing Levels
```java
LevelingCoreApi.getLevelServiceIfPresent().ifPresent(levelService -> {
    levelService.addLevel(playerUUID, 2);
    levelService.removeLevel(playerUUID, 1);
});
```

### Listening to Level & XP Events
You can register listeners to react to player progression events.

#### Level Up /Down Listeners
```java
levelService.registerLevelUpListener((playerUUID, newLevel) -> {
    // Handle level up
});

levelService.registerLevelDownListener((playerUUID, newLevel) -> {
    // Handle level down
});
```

#### XP Gain / Loss Listeners
```java
levelService.registerXpGainListener((playerUUID, amount) -> {
    // Handle XP gain
});

levelService.registerXpLossListener((playerUUID, amount) -> {
    // Handle XP loss
});
```

> ⚠️ Listener getter methods are provided for advanced integrations and debugging. Most plugins should only register listeners and should not modify listener lists directly.

# Support

If you encounter issues or have feature requests, please open an issue [here](https://github.com/AzureDoom/LevelingCore/issues).

<img width="655" height="619" alt="image" src="https://github.com/user-attachments/assets/ee5594ab-6470-41f6-b1ed-38adbcb4e63e" />
