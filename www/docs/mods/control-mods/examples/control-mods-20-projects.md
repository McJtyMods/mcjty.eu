---
sidebar_position: 3
title: In Control projects
sidebar_label: Projects
slug: /mods/control-mods/control-mods-20-projects
---

# In Control projects

Each project includes complete rule files for Minecraft 1.20.1 and newer, plus steps to check the results in game.

| Project | What you will build | Files |
|---|---|---|
| [The Wither awakens](#the-wither-awakens) | Unlock a new enemy when a boss appears | [`spawn.json`](../reference/control-mods-20.md#spawnjson), [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) |
| [The price of diamonds](#the-price-of-diamonds) | Increase the danger after players mine enough ore together | [`events.json`](../reference/control-mods-20.md#events), [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) |
| [Zombie apocalypse](#zombie-apocalypse) | Give players two days to prepare, protect a refuge, and strengthen the horde over time | [`phases.json`](../reference/control-mods-20.md#phase-system), [`areas.json`](../reference/control-mods-20.md#areas), [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson), [`spawn.json`](../reference/control-mods-20.md#spawnjson) |

:::tip Trying a project
Use a spare Minecraft instance with a test world. Worlds in the same instance share the files in `config/incontrol`. Back up your rules, save the files for one project, and run [`/incontrol reload`](../reference/control-mods-20.md#commands). Check for errors before testing.
:::

If you only need one rule, try the [Examples library](./control-mods-20-examples.md) or [Common recipes](./control-mods-20-recipes.md).

## The Wither awakens

A player summons a Wither. From then on, wither skeletons can appear in the Overworld, even after the boss dies.

### Remember that the Wither appeared

When a Wither reaches the [`onjoin`](../reference/control-mods-20.md#ic-onjoin) stage, [`setphase`](../reference/control-mods-20.md#ic-setphase) activates a [`phase`](../reference/control-mods-20.md#phase-system) called `wither`. Leave this name out of `phases.json` so the rule controls it directly.

```json title="spawn.json"
[
  {
    "mob": "minecraft:wither",
    "when": "onjoin",
    "setphase": "wither",
    "result": "default"
  }
]
```

### Unlock wither skeletons

The [custom spawner](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) checks the same phase before it tries to place a wither skeleton. The [`mindist`](../reference/control-mods-20.md#ic-mindist) and [`maxdist`](../reference/control-mods-20.md#ic-maxdist) settings limit the search to positions 20 to 90 blocks from a player in the Overworld.

```json title="spawner.json"
[
  {
    "mob": "minecraft:wither_skeleton",
    "persecond": 5,
    "attempts": 20,
    "phase": "wither",
    "amount": {
      "minimum": 1,
      "maximum": 1
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "mindist": 20,
      "maxdist": 90,
      "minheight": -64,
      "maxheight": 256,
      "maxthis": 10
    }
  }
]
```

### Test the two rules separately

1. Run [`/incontrol setphase wither`](../reference/control-mods-20.md#commands) and check [`/incontrol phases`](../reference/control-mods-20.md#commands). You can now test the spawner without fighting a boss.
2. In the Overworld, give the spawner time to find suitable positions. Run [`/incontrol showstats`](../reference/control-mods-20.md#commands) and check the server log for successful spawns.
3. Run [`/incontrol clearphase wither`](../reference/control-mods-20.md#commands). This stops further attempts from this rule. Existing skeletons stay in the world.
4. To test the full sequence, summon a Wither in your test world and check `/incontrol phases` again. The `wither` phase should now be active.

## The price of diamonds

The first 100 diamond ore blocks are safe. When players break the 101st block, a custom spawner starts trying to place wither skeletons around players in the Overworld. The players share one counter.

### Count the ore

Use a [`block_broken`](../reference/control-mods-20.md#block-broken) event with the [`number` action](../reference/control-mods-20.md#event-number) to add one to `diamonds` each time a player breaks regular diamond ore in the Overworld. Deepslate diamond ore has a different block ID and does not count here.

```json title="events.json"
[
  {
    "on": "block_broken",
    "parameters": {
      "block": {
        "block": "minecraft:diamond_ore"
      }
    },
    "conditions": {
      "dimension": "minecraft:overworld"
    },
    "number": {
      "name": "diamonds",
      "value": "+1"
    }
  }
]
```

<details>
<summary>Alternative counter using breakevents.json</summary>

If you already use [block rules](../reference/control-mods-20.md#break-and-place), you can count the same block with [`changenumber`](../reference/control-mods-20.md#ic-changenumber). This shorter version counts it in any dimension. Choose one counter so each block adds one.

```json title="breakevents.json"
[
  {
    "block": "minecraft:diamond_ore",
    "changenumber": "diamonds=+1"
  }
]
```

</details>

### Start spawning after the threshold

The [number condition](../reference/control-mods-20.md#number-system) uses [`gt(100)`](../reference/control-mods-20.md#numeric-expressions), which means strictly greater than 100. The counter enables repeated spawn attempts. To spawn a mob at the block each time a player mines it, see the [single-block event example](./control-mods-20-examples.md#events-spawn-wither-skeleton-when-diamond-ore-is-broken).

```json title="spawner.json"
[
  {
    "mob": "minecraft:wither_skeleton",
    "number": {
      "name": "diamonds",
      "expression": "gt(100)"
    },
    "persecond": 1,
    "attempts": 20,
    "amount": {
      "minimum": 1,
      "maximum": 1
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "mindist": 20,
      "maxdist": 90,
      "minheight": -64,
      "maxheight": 256,
      "maxthis": 10
    }
  }
]
```

### Test the boundary

1. Run [`/incontrol setnumber diamonds 99`](../reference/control-mods-20.md#commands) in your test world.
2. Break one `minecraft:diamond_ore` in the Overworld and check [`/incontrol numbers`](../reference/control-mods-20.md#commands). At 100, the spawner is still inactive.
3. Break another block of the same type. At 101, the spawner can make attempts. A successful spawn still needs a suitable location.
4. Run `/incontrol setnumber diamonds 0` to restart the count.

## Zombie apocalypse

Give players two days to prepare a refuge. From day 2, zombies can appear outdoors in daylight. Well-lit rooms and a box around spawn stay clear of new hostile spawns. On days 5 and 10 the zombies get stronger.

You can also watch [Building a zombie apocalypse with In Control](https://youtu.be/9Bd2QEjtIok).

### 1. Set the milestones

In Control starts at day 0 and counts night-to-day transitions in the Overworld. Use [`/incontrol days`](../reference/control-mods-20.md#commands) to read the counter. The upper bound [`maxdaycount`](../reference/control-mods-20.md#day-intervals) is exclusive, so `safe_time` covers days 0 and 1. The other [phases](../reference/control-mods-20.md#phase-system) stay active once they reach their [`mindaycount`](../reference/control-mods-20.md#day-intervals).

```json title="phases.json"
[
  {
    "name": "safe_time",
    "conditions": {
      "maxdaycount": 2
    }
  },
  {
    "name": "after_day2",
    "conditions": {
      "mindaycount": 2
    }
  },
  {
    "name": "after_day5",
    "conditions": {
      "mindaycount": 5
    }
  },
  {
    "name": "after_day10",
    "conditions": {
      "mindaycount": 10
    }
  }
]
```

### 2. Mark the refuge

Move the [box center](../reference/control-mods-20.md#areas) (`x`, `y`, `z`) to your world spawn. The box extends 50 blocks east and west, 40 up and down, and 50 north and south from that point. After reloading, use [`/incontrol viewarea spawn_safe 90`](../reference/control-mods-20.md#preview-an-area) to see the boundary for 90 seconds. The last file uses this area to block hostile spawns. Build walls to keep out mobs that walk in from outside.

```json title="areas.json"
[
  {
    "dimension": "minecraft:overworld",
    "name": "spawn_safe",
    "type": "box",
    "x": 0,
    "y": 60,
    "z": 0,
    "dimx": 50,
    "dimy": 40,
    "dimz": 50
  }
]
```

### 3. Add spawn attempts

The first [spawner rule](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) tries to spawn zombies even in daylight. From day 10, the second rule adds more attempts closer to players. The third uses [`and`](../reference/control-mods-20.md#ic-and) with [`biometags`](../reference/control-mods-20.md#ic-biometags) to add extra attempts high in mountain biomes. The rules can all run at the same time.

```json title="spawner.json"
[
  {
    "mob": "minecraft:zombie",
    "persecond": 0.5,
    "attempts": 20,
    "amount": { "minimum": 1, "maximum": 3 },
    "conditions": {
      "dimension": "minecraft:overworld",
      "norestrictions": true,
      "mindist": 30,
      "maxdist": 100,
      "minheight": 10,
      "maxheight": 200,
      "maxthis": 100
    }
  },
  {
    "phase": "after_day10",
    "mob": "minecraft:zombie",
    "persecond": 1,
    "attempts": 20,
    "amount": { "minimum": 2, "maximum": 5 },
    "conditions": {
      "dimension": "minecraft:overworld",
      "norestrictions": true,
      "mindist": 20,
      "maxdist": 100,
      "minheight": 10,
      "maxheight": 200,
      "maxthis": 200
    }
  },
  {
    "mob": "minecraft:zombie",
    "persecond": 1,
    "attempts": 20,
    "amount": { "minimum": 1, "maximum": 2 },
    "conditions": {
      "dimension": "minecraft:overworld",
      "norestrictions": true,
      "mindist": 20,
      "maxdist": 50,
      "minheight": 100,
      "maxheight": 300,
      "maxthis": 200,
      "and": {
        "biometags": "minecraft:is_mountain"
      }
    }
  }
]
```

### 4. Protect the refuge and scale the difficulty

The spawner uses [`norestrictions`](../reference/control-mods-20.md#ic-norestrictions). On 1.20.1 that bypasses the [`position`](../reference/control-mods-20.md#ic-position) check for these extra attempts. The [spawn stages](../reference/control-mods-20-concepts.md#the-spawn-lifecycle) explain why In Control runs the equipment rules before the admission rules, even though they appear later in the file.

* At [`finalize`](../reference/control-mods-20.md#ic-finalize), rule 5 adds health at night with [`healthadd`](../reference/control-mods-20.md#ic-healthadd). Its [`"continue": true`](../reference/control-mods-20.md#results-and-rule-order) lets rules 6 through 8 give zombies helmets and apply the appropriate boosts. Day 10 comes before day 5 in the file because both phases are active by then.
* At [`onjoin`](../reference/control-mods-20.md#ic-onjoin), rules 1 and 2 protect the refuge and the preparation period. Rule 3 uses [`maxlight`](../reference/control-mods-20.md#ic-maxlight) to allow zombies at block light 0 or 1, even in sunlight. Rule 4 blocks all remaining hostile mobs.

```json title="spawn.json"
[
  {
    "hostile": true,
    "area": "spawn_safe",
    "when": "onjoin",
    "result": "deny"
  },
  {
    "mob": "minecraft:zombie",
    "phase": "safe_time",
    "when": "onjoin",
    "result": "deny"
  },
  {
    "mob": "minecraft:zombie",
    "phase": "after_day2",
    "maxlight": 1,
    "when": "onjoin",
    "result": "allow"
  },
  {
    "hostile": true,
    "when": "onjoin",
    "result": "deny"
  },
  {
    "mob": "minecraft:zombie",
    "when": "finalize",
    "mintime": 13000,
    "maxtime": 23000,
    "healthadd": 10,
    "continue": true
  },
  {
    "mob": "minecraft:zombie",
    "phase": "after_day10",
    "when": "finalize",
    "result": "allow",
    "healthmultiply": 3.0,
    "damagemultiply": 2.5,
    "speedmultiply": 1.3,
    "armorhelmet": ["minecraft:iron_helmet", "minecraft:golden_helmet"]
  },
  {
    "mob": "minecraft:zombie",
    "phase": "after_day5",
    "when": "finalize",
    "result": "allow",
    "healthmultiply": 2.0,
    "damagemultiply": 1.5,
    "speedmultiply": 1.15,
    "armorhelmet": ["minecraft:iron_helmet", "minecraft:golden_helmet"]
  },
  {
    "mob": "minecraft:zombie",
    "when": "finalize",
    "result": "allow",
    "armorhelmet": ["minecraft:iron_helmet", "minecraft:golden_helmet"]
  }
]
```

### Test the refuge and milestones

Set the counter with [`/incontrol days 2`](../reference/control-mods-20.md#commands), for example, then use [`/incontrol phases`](../reference/control-mods-20.md#commands) to check the active phases. Test with fresh spawns outside the refuge at the same time of day so the nighttime health bonus stays consistent.

| Day | What to check |
|---|---|
| 0 or 1 | `safe_time` is active. Zombies are blocked even outside the refuge. |
| 2 | `after_day2` is active. Zombies can appear in low block light outside the refuge. |
| 5 | New zombies get the first set of health, damage, and speed boosts. |
| 10 | New zombies get the stronger boosts and the extra spawner rule becomes active. |

To test the refuge, run [`/incontrol debug`](../reference/control-mods-20-debugging.md#record-a-spawn-attempt) before a zombie tries to spawn inside it. Use [`/incontrol debug lastfail minecraft:zombie 1`](../reference/control-mods-20-debugging.md#look-up-a-denial) to inspect the last denial by rule 1. In the [spawn report](../reference/control-mods-20-debugging.md#read-a-report), look for `finalize` checks followed by `onjoin - denied by #1`. Run `/incontrol debug` again when finished.

For a version built around ruined cities, see the [Lost Cities apocalypse tutorial](../../lost-cities/apocalypse-tutorial.md).
