# Home page

## Welcome!

Welcome to the ExplodeAny wiki! This project aims to be a reliable source of information for the plugin, providing resources like a list of all available permissions, commands and featuring a complete configuration reference and tutorial.

## Getting started

When ExplodeAny is run for the first time, it will generate a default configuration file (`config.yml`) in the plugin's data folder. This file contains all the available configuration options and their default values. You can edit this file to customize the plugin's behavior to your liking.

Use the [tutorial](Tutorial.md) for more information on how to configure the plugin step by step. If you need a full reference, check the [configuration documentation](Configuration.md).

If you need help, feel free to ask questions in the [support server](https://discord.com/invite/EsyBsjqMn6).

## Sample configuration

Here is a sample configuration for you to get started

- TNT breaks obsidian after around 2 hits on the surface (`Damage: 50.0`), but deals half the damage (`UnderwaterDamageFactor: 0.5`) when underwater
- TNT damage decreases linearly over distance from the center of the explosion (`DistanceAttenuationFactor: 1.0`)
- TNT breaks underwater as it does on the surface (`ExplosionDamageBlocksUnderwater: true`)
- TNT removes waterlogged state from nearby blocks, allowing to break stairs and other unbreakable blocks (`ExplosionRemoveWaterloggedStateFromNearbyBlocks: true`)
- Obsidian will be dropped as a block item when destroyed by TNT (`DropChance: 100.0`)

```yaml
VanillaEntity:
  TNT:
    Properties:
      ExplosionDamageBlocksUnderwater: true
      ExplosionRemoveWaterloggedStateFromNearbyBlocks: true
    Materials:
      OBSIDIAN:
        Damage: 50.0
        UnderwaterDamageFactor: 0.5
        DistanceAttenuationFactor: 1.0
        DropChance: 100.0
```

What if we wanted obsidian to regenerate after a certain time without being hit?

- Obsidian starts regenerating after 15s are passed from the last hit (`DelayBeforeStartRegenerating: 15s`)
- Obsidian takes 2 minutes to fully regenerate (`TimeToFullRegeneration: 2m`)

```yaml
Materials:
  OBSIDIAN:
    TimeToFullRegeneration: 2m
    DelayBeforeStartRegenerating: 15s
```

But what if we wanted not only obsidian to be affected by this configuration, but also crying obsidian?

- We define a group (`MyDearBlocks`) that uses a wildcard (`*OBSIDIAN`) to match everything that ends with `OBSIDIAN`, like `CRYING_OBSIDIAN`
- We replace OBSIDIAN with the name of the group, `MyDearBlocks`, in the materials section and in the entity-materials section.

```yaml
Groups:
  MyDearBlocks:
    - *OBSIDIAN

Materials:
  MyDearBlocks: # <-- We replace OBSIDIAN with the name of the group
    TimeToFullRegeneration: 2m
    DelayBeforeStartRegenerating: 15s

VanillaEntity:
  TNT:
    Properties:
      ExplosionDamageBlocksUnderwater: true
      ExplosionRemoveWaterloggedStateFromNearbyBlocks: true
    Materials:
      MyDearBlocks: # <-- We replace OBSIDIAN with the name of the group
        Damage: 50.0
        UnderwaterDamageFactor: 0.5
        DistanceAttenuationFactor: 1.0
        DropChance: 100.0
```
