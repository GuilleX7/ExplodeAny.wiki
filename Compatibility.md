# Compatibility

**ExplodeAny is compatible with Bukkit-based/Folia-based servers 1.8+ and can run on Java 8+.** However, your Minecraft version or your server implementation might not have support for the whole set of features. Also, please note that support for entities, materials, particles and sounds depend on the Minecraft version that your server is using.

## Feature availability

Below you can find a list with all caveats:

### Particles

- **Bukkit 1.16 or higher**
  - Full support
- **Bukkit 1.13.2 or lower**
  - Reduced particle compatibility: "force" will not be used when spawning particles
- **Bukkit 1.12.2 or lower**
  - Redstone particles can't be colored and material can't be used for particles
- **Bukkit 1.8.8 or lower**
  - Not supported

### External plugin: Magic

- **Bukkit 1.16 or higher**
  - Full support
- **Bukkit 1.15.2 or lower**
  - No compatibility with Magic: Magic explosions will be considered Vanilla

### Checktool: showing boss bar

- **Bukkit 1.9 or higher**
  - Full support
- **Bukkit 1.8.8 or lower**
  - Not supported

### TNT specific entity properties: MinimumTravelDistanceToDamageBlocksUnderwater, DisableExplosionChaining

- **Bukkit 1.20 or higher**
  - Full support
- **Bukkit 1.19.4 or lower**
  - Not supported
- **Paper 1.13 or higher**
  - Full support
- **Paper 1.12.2 or lower**
  - Not supported

## Current supported plugins
Although they’re not necessary for the plugin to work, ExplodeAny will enable support for them if they are loaded.

- **Cannons** (https://www.spigotmc.org/resources/cannons.56764/)
- **Magic** (https://www.spigotmc.org/resources/magic.1056/)
- **QualityArmory** (https://www.spigotmc.org/resources/quality-armory.47561/)
- **ThrowableCreeperEggs** (https://www.spigotmc.org/resources/throwable-creeper-eggs.75877/)
- **Forge/Fabric/other mods:** Any mod that adds custom entities and uses Vanilla explosions is supported through 'CustomEntity' section in the configuration. (For instance, https://www.curseforge.com/minecraft/mc-mods/mrcrayfishs-gun-mod)