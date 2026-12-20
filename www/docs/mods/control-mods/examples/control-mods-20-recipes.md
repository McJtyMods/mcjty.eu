---
sidebar_position: 1
title: Common In Control recipes
sidebar_label: Common recipes
slug: /mods/control-mods/control-mods-20-recipes
---

# Common In Control recipes

Start with the recipe closest to your goal. Copy the complete file, test it, and then change one value at a time. If JSON is unfamiliar, complete [Getting started](../control-mods-20-getting-started.md) first.

## Beginner recipes

### Disable one or more mobs

Use [`onjoin`](../reference/control-mods-20.md#ic-onjoin) if the restriction must also cover spawn eggs and commands. The [`mob`](../reference/control-mods-20.md#ic-mob) condition accepts a list of IDs.

```json title="spawn.json"
[
  {
    "mob": ["minecraft:creeper", "minecraft:phantom"],
    "when": "onjoin",
    "result": "deny"
  }
]
```

Test: try both spawn eggs. Neither mob should enter the world.

### Disable natural hostile spawning but keep spawn eggs and commands

Omitting [`when`](../reference/control-mods-20.md#spawnjson) uses the [`position`](../reference/control-mods-20.md#ic-position) stage. Spawn eggs and commands skip that check, so they still work. To block them too, use [`onjoin`](../reference/control-mods-20.md#ic-onjoin).

```json title="spawn.json"
[
  {
    "hostile": true,
    "result": "deny"
  }
]
```

Test this by waiting in a dark area. A spawn egg is not a valid test for this particular rule.

### Permit only selected hostile mobs

Put the [`onjoin`](../reference/control-mods-20.md#ic-onjoin) exceptions before the broad denial. The [`default` result](../reference/control-mods-20.md#results-and-rule-order) lets zombies and skeletons through. The next rule denies other [`hostile`](../reference/control-mods-20.md#ic-hostile) mobs.

```json title="spawn.json"
[
  {
    "mob": ["minecraft:zombie", "minecraft:skeleton"],
    "when": "onjoin",
    "result": "default"
  },
  {
    "hostile": true,
    "when": "onjoin",
    "result": "deny"
  }
]
```

## Intermediate recipes

### Block new mobs while keeping existing ones

Use [`"firstjoin": true`](../reference/control-mods-20.md#first-joins-firstjoin) with [`"when": "onjoin"`](../reference/control-mods-20.md#ic-onjoin) to stop new creepers, including those created by spawn eggs and commands, while letting existing creepers reload or transfer between dimensions.

```json title="spawn.json"
[
  {
    "mob": "minecraft:creeper",
    "when": "onjoin",
    "firstjoin": true,
    "result": "deny"
  }
]
```

Create a creeper before enabling the rule, then run [`/incontrol reload`](../reference/control-mods-20.md#commands). A creeper spawn egg should now fail, while the existing creeper should remain after saving and reopening the world.

Changing [`firstjoin`](../reference/control-mods-20.md#first-joins-firstjoin) to `false` targets returning mobs instead. Removing it makes the rule apply on every join, including reloads and dimension transfers.

### Make zombies spawn more often

Use [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) to add extra attempts alongside vanilla zombie spawning. Set [`mindist`](../reference/control-mods-20.md#ic-mindist) and [`maxdist`](../reference/control-mods-20.md#ic-maxdist) to control how far from players the zombies can appear.

```json title="spawner.json"
[
  {
    "mob": "minecraft:zombie",
    "persecond": 0.25,
    "attempts": 20,
    "amount": {
      "minimum": 1,
      "maximum": 2
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "mindist": 25,
      "maxdist": 80,
      "minheight": -64,
      "maxheight": 320,
      "maxthis": 80
    }
  }
]
```

Each second, [`persecond`](../reference/control-mods-20.md#ic-persecond) gives this rule a 25% chance to run. The rule tries up to 20 positions ([`attempts`](../reference/control-mods-20.md#ic-attempts)) to place one or two zombies ([`amount`](../reference/control-mods-20.md#ic-amount)). The [`maxthis`](../reference/control-mods-20.md#ic-maxthis) limit stops further attempts once the count reaches 80.

### Make newly spawned zombies stronger

Use [`finalize`](../reference/control-mods-20.md#ic-finalize) to set equipment and attributes. Here [`healthmultiply`](../reference/control-mods-20.md#ic-healthmultiply) doubles health and [`armorhelmet`](../reference/control-mods-20.md#ic-armorhelmet) equips an iron helmet.

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "when": "finalize",
    "healthmultiply": 2.0,
    "damagemultiply": 1.5,
    "armorhelmet": "minecraft:iron_helmet"
  }
]
```

Test: spawn a zombie and verify that it has the helmet. The health and damage changes are easier to confirm in combat or with an entity-inspection tool.

### Keep a safe area around world spawn

Define a named box in [`areas.json`](../reference/control-mods-20.md#areas).

```json title="areas.json"
[
  {
    "dimension": "minecraft:overworld",
    "name": "spawn_safe",
    "type": "box",
    "x": 0,
    "y": 64,
    "z": 0,
    "dimx": 50,
    "dimy": 64,
    "dimz": 50
  }
]
```

In [`spawn.json`](../reference/control-mods-20.md#spawnjson), check the [`area`](../reference/control-mods-20.md#areas) at the [`onjoin`](../reference/control-mods-20.md#ic-onjoin) stage to block hostile mobs inside the box.

```json title="spawn.json"
[
  {
    "hostile": true,
    "area": "spawn_safe",
    "when": "onjoin",
    "result": "deny"
  }
]
```

After reloading, run [`/incontrol viewarea spawn_safe`](../reference/control-mods-20.md#preview-an-area) to see the protected boundary. Walk across the outline and use [`/incontrol area`](../reference/control-mods-20.md#commands) to check which side is inside `spawn_safe`.

## Advanced projects

[Projects](./control-mods-20-projects.md) walks you through combining several rule files and testing the results in game. For individual techniques, browse the [Examples library](./control-mods-20-examples.md) by topic.
