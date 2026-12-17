---
sidebar_position: 8
title: In Control examples library
---

# Examples library (1.20.1 and newer)

This is the complete examples library. If you are new to In Control, begin with the shorter [Common recipes](./control-mods-20-recipes.md) and read [How rules work](./control-mods-20-concepts.md) before copying a multi-file scenario.

## Find an example

| Goal | Examples |
|---|---|
| Restrict spawning | [Safe area](#using-areas-for-safe-spawn), [biome allow-list](#spawns-allow-only-in-plains-biome), [mob count limit](#spawn-prevent-too-many-zombies), [height restriction](#spawn-allow-based-on-height) |
| Modify spawned mobs | [Stronger mobs](#spawn-beefed-up-mobs), [danger after a wither](#making-a-dangerous-world-after-spawning-a-wither) |
| Add or increase spawning | [Villagers in water](#spawner-spawn-villagers-in-water), [more mobs after day 20](#spawner-increase-hostile-mob-spawns-after-day-20), [more zombies](#getting-zombies-to-spawn-more) |
| Loot, effects, and block breaking | [Loot](#loot-examples), [effects](#effect-examples), [block breaking](#break-events) |
| Click a block or entity | [Remove a block or change a mob's health](#left-click-examples), [replace a block or lock a chest](#right-click-examples), [repair an entity with several materials](#repair-an-entity-in-two-steps) |
| Event-driven behavior | [Mob killed](#events-spawn-chickens-when-a-cow-is-killed), [block broken](#events-spawn-wither-skeleton-when-diamond-ore-is-broken), [replacing mobs](#replacing-mobs) |
| KubeJS integration | [Server persistent-data conditions](#kubejs-server-persistent-data-conditions) |
| Complete advanced scenario | [Zombie apocalypse](#scenario-zombie-apocalypse-world) |

:::tip Before testing
Copy the complete fenced block into the filename shown above it, validate supported files with the [Control Validator](/control-validator), save, and run `/incontrol reload`. Test the same spawn source described by the example; spawn eggs do not exercise an ordinary `position` rule.
:::

### Using areas for safe spawn

Using this in `areas.json` you can define a safe zone around spawn:

```json
[
  {
    "dimension": "minecraft:overworld",
    "name": "spawn",
    "type": "box",
    "x": 0,
    "y": 60,
    "z": 0,
    "dimx": 50,
    "dimy": 50,
    "dimz": 50
  }
]
```

And then in `spawn.json`:

```json
[
  {
    "hostile": true,
    "area": "spawn",
    "when": "onjoin",
    "result": "deny"
  }
]
```


### Phases for time control

Define a phase that is true if we are after day 10.
You can then use this phase in all In Control rules:

```json
[
  {
    "name": "after_day10",
    "conditions": {
        "mindaycount": 10
    }
  }
]
```

Define phases depending on a 10 day cycle and where in the cycle we are. These phases can then be used by spawner.json (for example) to spawn the correct creatures:

```json
[
  {
    "name": "zombietime",
    "conditions": {
      "daycount": "repeat(10,0,1)"
    }
  },
  {
    "name": "creepertime",
    "conditions": {
      "daycount": "repeat(10,2,3)"
    }
  },
  {
    "name": "skeletontime",
    "conditions": {
      "daycount": "repeat(10,4,5)"
    }
  }
]
```

### KubeJS server persistent-data conditions

The optional `kubejs` condition reads top-level values from KubeJS's `server.persistentData`. Values placed only in KubeJS's `global` object do not match. This complete `spawn.json` rule matches only when all three persistent-data values have compatible types and values:

```json title="spawn.json"
[
  {
    "kubejs": [
      {
        "variable": "Potato",
        "bool": true
      },
      {
        "variable": "Amount",
        "condition": ">=",
        "int": 5
      },
      {
        "variable": "Ratio",
        "condition": "<",
        "double": 2.5
      }
    ],
    "result": "deny"
  }
]
```

In `spawner.json`, put `kubejs` inside `conditions.and` or `conditions.not`, not directly in `conditions`. Every condition in `and` must match. If a condition in `not` matches, the candidate is rejected. In this example, `Amount` must be at least `5`, while `Disabled` must not be `true`:

```json title="spawner.json"
[
  {
    "mob": "minecraft:zombie",
    "conditions": {
      "dimension": "minecraft:overworld",
      "and": {
        "kubejs": [
          {
            "variable": "Amount",
            "condition": ">=",
            "int": 5
          }
        ]
      },
      "not": {
        "kubejs": {
          "variable": "Disabled",
          "bool": true
        }
      }
    }
  }
]
```

See the [KubeJS condition reference](./control-mods-20.md#kubejs-server-persistent-data) for the accepted value types, numeric operators, and all supported rule files.

### Spawns: allow only in plains biome

Here are some examples for `spawn.json`.

This example allows only spawns in plains biomes.
All other spawns are prevented:

```json title="spawn.json"
[
  {
    "biome": "minecraft:plains",
    "result": "allow"
  },
  {
    "result": "deny"
  }
]
```

### Spawn: prevent all hostile mob spawns but allow spawn eggs and summon

This example prevents all hostile mob spawns. We use 'onjoin' here which is a much stronger test that normally
also prevents spawn eggs and summon from working. In this example we specifically allow those first:

```json title="spawn.json"
[
  {
    "hostile": true,
    "when": "onjoin",
    "spawntype": ["mob_summoned", "spawn_egg"],
    "result": "default"
  },
  {
    "hostile": true,
    "when": "onjoin",
    "result": "deny"
  }
]
```

### Spawn: prevent too many zombies

Simple script to disable spawns of a particular type of mob if there are too many (not more then 10):

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "mincount": 10,
    "result": "deny"
  }
]
```

Prevent all zombies based on the total number of hostile mobs. i.e. no zombies spawn if there are
already more then 50 hostile mobs:

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "mincount": {
      "amount": 50,
      "hostile": true
    },
    "result": "deny"
  }
]
```

Just prevent all zombies. Nothing else is changed:

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "result": "deny"
  }
]
```

Just prevent all zombies, even from spawners. This is a much stronger test. Nothing else is changed:

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "when": "onjoin",
    "result": "deny"
  }
]
```

### Spawn: prevent all passive mobs in a dimension

This example prevents ALL passive mob spawns in a certain dimension:

```json title="spawn.json"
[
  {
    "passive": true,
    "dimension": "dimensionmod:funkydim",
    "when": "onjoin",
    "result": "deny"
  }
]
```

### Spawn: allow some specific mobs only

Only allow creepers, skeletons and passive mobs:

```json title="spawn.json"
[
  {
    "mob": ["minecraft:creeper", "minecraft:skeleton"],
    "result": "default"
  },
  {
    "passive": true,
    "result": "default"
  },
  {
    "result": "deny"
  }
]
```

### Spawn: allow based on height

Disallow hostile mob spawns above 50.
Below 50 only allow spawns on stone and cobblestone:

```json title="spawn.json"
[
  {
    "minheight": 50,
    "hostile": true,
    "result": "deny"
  },
  {
    "maxheight": 50,
    "block": ["minecraft:stone", "minecraft:cobblestone"],
    "result": "allow"
  },
  {
    "result": "deny"
  }
]
```

### Spawn: beefed up mobs

Make all mobs on the surface very dangerous.
Underground there is a small chance of spawning invisible but weak zombies.
In addition, zombies and skeleton on the surface spawn with helmets, so they don't burn:

```json title="spawn.json"
[
  {
    "mob": ["minecraft:skeleton","minecraft:zombie"],
    "seesky": true,
    "when": "finalize",
    "result": "allow",
    "healthmultiply": 2,
    "damagemultiply": 2,
    "speedmultiply": 2,
    "armorhelmet": ["minecraft:iron_helmet", "minecraft:golden_helmet"]
  },
  {
    "seesky": true,
    "hostile": true,
    "when": "finalize",
    "result": "allow",
    "healthmultiply": 2,
    "damagemultiply": 2,
    "speedmultiply": 2
  },
  {
    "seesky": false,
    "random": 0.1,
    "when": "finalize",
    "mob": "minecraft:zombie",
    "result": "allow",
    "healthmultiply": 0.5,
    "potion": "minecraft:invisibility,10000,1"
  }
]
```

Make all zombies have more health and be able to jump higher:

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "result": "default",
    "when": "finalize",
    "healthmultiply": 2,
    "nbt": {
      "attributes": [
        {
          "id": "minecraft:generic.jump_strength",
          "base": 0.6,
          "modifiers": [
            {
              "amount": 1.0,
              "id": "minecraft:generic.jump_strength",
              "operation": "add_value"
            }
          ]
        }
      ]
    }
  }
]
```

### Loot examples

Here are some examples for `loot.json`.

Make blazes only spawn blaze rods if they are killed by a player in a nether fortress.
The amount of blazerods will be higher if the looting level is higher:

```json title="loot.json"
[
  {
    "mob": "minecraft:blaze",
    "remove": "minecraft:blaze_rod"
  },
  {
    "mob": "minecraft:blaze",
    "structure": "Fortress",
    "player": true,
    "item": "minecraft:blaze_rod",
    "itemcount": "2-3/3-4/4-6"
  }
]
```

Let the wither only drop a netherstar if it is killed with a stick:

```json title="loot.json"
[
  {
    "mob": "minecraft:wither",
    "remove": "minecraft:nether_star"
  },
  {
    "mob": "minecraft:wither",
    "player": true,
    "helditem": "minecraft:stick",
    "item": "minecraft:nether_star"
  }
]
```

In this example zombies will drop an enchanted diamond sword:

```json title="loot.json"
  {
    "mob": "minecraft:zombie",
    "player": true,
    "item": "minecraft:diamond_sword",
    "nbt": {
      "ench": [
        {
          "lvl": 3,
          "id": 22
        }
      ]
    }
  }
```

### Effect examples

Here are a few examples for `effects.json`:

This example makes the player get poison effect if they are outside in the overworld.
They will be put on fire if they goe to the nether, and they will get the slowness effect if they are holding a stone tool:

```json title="effects.json"
[
  {
    "timeout": 20,
    "dimension": "minecraft:overworld",
    "seesky": true,
    "potion": "minecraft:poison,21,1"
  },
  {
    "timeout": 20,
    "dimension": "minecraft:the_nether",
    "fire": 20
  },
  {
    "timeout": 20,
    "helditem": [ "minecraft:stone_pickaxe", "minecraft:stone_axe", "minecraft:stone_shovel", "minecraft:stone_sword" ],
    "potion": "minecraft:slowness,21,3"
  }
]
```

In the following example the player will get hurt if they stand on an RFTools powercell that has a lot of energy in it:

```json title="effects.json"
[
  {
    "timeout": 10,
    "block": {
      "block": "rftoolspower:dimensionalcell_simple",
      "energy": ">10000"
    },
    "damage": "minecraft:hot_floor=3"
  }
]
```

With this example the player will be put on fire if they even look at lava:

```json title="effects.json"
[
  {
    "timeout": 10,
    "blockoffset": {
      "look": true
    },
    "block": "minecraft:lava",
    "fire": 20
  }
]
```

### Break Events

Here are a few examples for `breakevents.json`:


This example prevents the player from breaking diamond ore with an iron pickaxe:

```json title="breakevents.json"
[
 {
   "playerhelditem": "minecraft:iron_pickaxe",
   "block": "minecraft:diamond_ore",
   "message": "You cannot mine this!",
   "result": "deny"
 }
]

```

In the next example diamond ore can only be broken with an undamaged pickaxe:

```json title="breakevents.json"
[
  {
    "playerhelditem": {
      "item": "minecraft:iron_pickaxe",
      "damage": ">=1"
    },
    "block": "minecraft:diamond_ore",
    "message": "You cannot mine this!",
    "result": "deny"
  }
]
```

And in this example the pickaxe has to be enchanted with a specific enchantment:

```json title="breakevents.json"
[
  {
    "playerhelditem": {
      "item": "minecraft:iron_pickaxe",
      "nbt": [
        {
          "tag": "ench",
          "contains": [
            {
              "tag": "id",
              "value": 34
            }
          ]
        }
      ]
    },
    "block": "minecraft:diamond_ore",
    "result": "allow"
  },
  {
    "block": "minecraft:diamond_ore",
    "message": "You cannot mine this!",
    "result": "deny"
  }
]

```

With 50% chance give an extra diamond when the player mines a diamond ore block:

```json title="breakevents.json"
[
  {
    "playerhelditem": {
      "item": "minecraft:diamond_pickaxe"
    },
    "block": "minecraft:diamond_ore",
    "random": 0.5,
    "give": "minecraft:diamond",
    "result": "allow"
  }
]
```


### Left click examples

Left-click dirt with an empty hand to remove it and drop its normal loot. Left-click a sheep with a stick to set its maximum and current health to 16. The sheep takes no damage from the click.

This file uses the health attribute ID for 1.20.1 and 1.21.1. On 26.2 and 26.3, change `minecraft:generic.max_health` to `minecraft:max_health`. See the [click rule version table](./control-mods-20.md#left-click-and-right-click).

```json title="leftclicks.json"
[
  {
    "block": "minecraft:dirt",
    "helditem": {"empty": true},
    "setblock": "minecraft:air",
    "dropblock": true,
    "result": "deny"
  },
  {
    "entity": "minecraft:sheep",
    "helditem": "minecraft:stick",
    "attributes": {"minecraft:generic.max_health": 16},
    "nbt": {"Health": 16},
    "result": "deny"
  }
]
```

Both rules use `"result":"deny"` so the actions replace normal mining or attacking. To run an action and let the attack continue, use `"result":"default"`.

### Right click examples

Right-click sand with a stick to turn it into glass. The rule takes one stick and leaves no sand drop. Add `"dropblock":true` to drop the original sand as well.

```json title="rightclicks.json"
[
  {
    "block": "minecraft:sand",
    "helditem": "minecraft:stick",
    "consume": true,
    "setblock": "minecraft:glass",
    "result": "deny"
  }
]
```

To spend a stick from the off hand, add `"hand":"off"` to the rule and leave your main hand empty. Minecraft must try the off hand for the rule to run.

On **1.20.1 and 1.21.1**, these rules edit a barrel in place and keep its inventory. Right-click with an empty main hand to set the lock. Right-click with a tripwire hook to clear it. The `matchnbt` check leaves barrels with other lock names alone when using the hook.

```json title="rightclicks.json"
[
  {
    "block": "minecraft:barrel",
    "hand": "main",
    "helditem": {"empty": true},
    "nbt": {"Lock": "Workshop"},
    "result": "deny"
  },
  {
    "block": "minecraft:barrel",
    "helditem": "minecraft:tripwire_hook",
    "matchnbt": {"Lock": "Workshop"},
    "nbt": {"Lock": ""},
    "result": "deny"
  }
]
```

On **26.2 and 26.3**, the lock format changed. To try a simple edit on these versions, use just the first rule and replace `"nbt":{"Lock":"Workshop"}` with `"nbt":{"CustomName":"Workshop"}` to name the barrel.

The following chest rules use the existing `playerhelditem` condition. A player can open a chest only with a stick in the main hand.

```json title="rightclicks.json"
[
 {
   "playerhelditem": "minecraft:stick",
   "block": "minecraft:chest",
   "result": "allow"
 },
 {
   "block": "minecraft:chest",
   "message": "The chest is locked!",
   "result": "deny"
 }
]

```

If we extend this example with another rule then we can also make sure that the chest can be opened without sticks provided the chest itself contains sufficient sticks:

```json title="rightclicks.json"
[
  {
    "playerhelditem": "minecraft:stick",
    "block": "minecraft:chest",
    "result": "allow"
  },
  {
    "block": {
      "block": "minecraft:chest",
      "contains": {
        "item": "minecraft:stick",
        "count": ">10"
      }
    },
    "result": "allow"
  },
  {
    "block": "minecraft:chest",
    "message": "The chest is locked!",
    "result": "deny"
  }
]
```

### Repair an entity in two steps

Right-click an iron golem with **two copper ingots**, then with **one redstone dust**. The second step restores the golem to 100 health. Each golem remembers its own progress across saves, so another player can finish the job. See the [click rule reference](./control-mods-20.md#left-click-and-right-click) for supported versions.

```json title="rightclicks.json"
[
  {
    "entity": "minecraft:iron_golem",
    "helditem": "minecraft:copper_ingot",
    "notentitydata": {"frame": true},
    "consume": 2,
    "setentitydata": {"frame": true},
    "result": "deny"
  },
  {
    "entity": "minecraft:iron_golem",
    "helditem": "minecraft:redstone",
    "entitydata": {"frame": true},
    "notentitydata": {"repaired": true},
    "consume": 1,
    "nbt": {"Health": 100},
    "setentitydata": {"repaired": true},
    "result": "deny"
  }
]
```

Try redstone first or hold just one copper ingot. Neither action should cost anything. After the copper step, try copper again. The `frame` flag prevents a second charge. The `repaired` flag does the same for redstone. This example allows one repair per golem, even if it takes damage later.

**Adapting the repair to a modded entity.** Replace the entity ID and materials. The `setentitydata` action records progress for your rules. The `nbt` action performs the actual repair here. Compare the target's saved data before and after a normal repair to find the field to change in place of `Health`. For repeatable repairs, reset both flags to `false` when the target breaks again.

To inspect the nearest golem, run `/data get entity @e[type=minecraft:iron_golem,sort=nearest,limit=1]`. To see just its progress after the first step, append a space and the path for your loader.

| Loader | Path for `/data get entity` |
|---|---|
| Forge | `ForgeData.incontrol` |
| NeoForge | `NeoForgeData.incontrol` |
| Fabric | `"fabric:attachments"."incontrol:click_data"` |

Use the same `entitydata` conditions on every loader. The paths in this table are only for inspecting saved data.

### Events: spawn chickens when a cow is killed

In this example we spawn a random amount of chickens when a cow is killed:

```json
[
  {
    "on": "mob_killed",
    "parameters": {
      "mob": "minecraft:cow",
      "player": true
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "random": 0.3
    },
    "spawn": {
      "mob": "minecraft:chicken",
      "mindistance": 3,
      "maxdistance": 5,
      "mincount": 2,
      "maxcount": 3,
      "attempts": 20
    }
  }
]
```

### Events: spawn wither skeleton when diamond ore is broken 

In this example we possibly spawn a wither skeleton when we break a diamond ore block:

```json
[
  {
    "on": "block_broken",
    "parameters": {
      "block": {
        "block": "minecraft:diamond_ore"
      }
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "random": 0.3
    },
    "spawn": {
      "mob": "minecraft:wither_skeleton",
      "mindistance": 0,
      "maxdistance": 2,
      "attempts": 20,
      "norestrictions": true
    }
  }
]
```

### Spawner: spawn villagers in water

Spawns random villagers near the player in water.
Using `groupdistance` these villager groups will spawn near each other (only for 1.18 and higher):

```json
[
  {
    "mob": "minecraft:villager",
    "persecond": 0.5,
    "attempts": 20,
    "amount": {
      "minimum": 2,
      "maximum": 5,
      "groupdistance": 3
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "inwater": true,
      "mindist": 5,
      "maxdist": 20,
      "minheight": 45,
      "maxheight": 175,
      "maxthis": 20
    }
  }
]
```

### Spawner: increase hostile mob spawns after day 20

In the following example we globally increase hostile mob spawns after day 20 (using phases).

First `phases.json`:

```json title="phases.json"
[
  {
    "name": "after_day20",
    "conditions": {
        "mindaycount": 20
    }
  }
]
```

Then `spawner.json`:

```json title="spawner.json"
[
  {
    "phase": "after_day20",
    "mobsfrombiome": "monster",
    "persecond": 0.5,
    "attempts": 20,
    "amount": {
      "minimum": 2,
      "maximum": 5
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "maxhostile": 200
    }
  }
]
```

### Spawner: advanced example, extra mobs in deserts

Here is a more advanced example where `spawn.json` and `spawner.json` are used together to get full control.
Let's say you want to spawn some extra mobs in deserts but otherwise keep vanilla spawn rates the same.
So first add a rule to `spawner.json` to add new spawns.
Basically we add skeletons and zombies with a maximum of 100 per mob (so maximum 100 skeletons and maximum 100 zombies):

```json
[
  {
    "mob": ["minecraft:skeleton", "minecraft:zombie"],
    "persecond": 0.5,
    "attempts": 20,
    "amount": {
      "minimum": 2,
      "maximum": 5
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "mindist": 25,
      "maxdist": 100,
      "minheight": 15,
      "maxheight": 200,
      "maxthis": 100
    }
  }
]
```

But we only want these extra mobs in deserts.
So you could do this in `spawn.json`:


```json title="spawn.json"
[
  {
    "mob": ["minecraft:skeleton", "minecraft:zombie"],
    "dimension": "minecraft:overworld",
    "biome": "minecraft:desert",
    "result": "default"
  },
  {
    "mob": ["minecraft:skeleton", "minecraft:zombie"],
    "dimension": "minecraft:overworld",
    "result": "deny"
  }
]
```

But that's not good.
These two rules will allow the zombies and skeletons to spawn in the desert, but they will get denies everywhere else.
We don't want to touch spawns of zombies and skeletons outside deserts.
So let's modify the rules in `spawn.json`:

```json title="spawn.json"
[
  {
    "mob": ["minecraft:skeleton", "minecraft:zombie"],
    "dimension": "minecraft:overworld",
    "biome": "minecraft:desert",
    "result": "default"
  },
  {
    "mob": ["minecraft:skeleton", "minecraft:zombie"],
    "dimension": "minecraft:overworld",
    "incontrol": true,
    "result": "deny"
  }
]
```

Basically by adding `"incontrol": true` to the second rule we will only deny spawns outside deserts if they were spawned by In Control.
All normal mob spawns will stay normal.

### Spawner: extra mobs in deserts on the surface but not in villages 

This example is similar to the previous one, but we demonstrate the usage of the new 'and' and 'not' format. This is more optimized and
means we no longer need rules in `spawn.json`:

```json title="spawner.json"
[
  {
    "mob": ["minecraft:skeleton", "minecraft:zombie"],
    "persecond": 0.5,
    "attempts": 20,
    "amount": {
      "minimum": 2,
      "maximum": 5
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "mindist": 25,
      "maxdist": 100,
      "minheight": 15,
      "maxheight": 200,
      "maxthis": 100,
      "and": {
        "biome": "minecraft:desert",
        "seesky": true
      },
      "not": {
        "structuretags": "minecraft:village"
      }
    }
  }
]
```


### Getting Zombies to spawn more

This is commonly requested so I decided to add an example here. First you need to add a rule to `spawner.json`
to make them spawn more. This can be done with the following rule. This will make zombies spawn up to a maximum of 200.
Using 'norestrictions' should also make them spawn during daylight:

```json
[
  {
    "mob": "minecraft:zombie",
    "persecond": 0.5,
    "attempts": 20,
    "amount": {
      "minimum": 2,
      "maximum": 5
    },
    "conditions": {
      "dimension": "minecraft:overworld",
      "norestrictions": true,
      "mindist": 25,
      "maxdist": 100,
      "minheight": 15,
      "maxheight": 200,
      "maxthis": 200
    }
  }
]
```

If needed you can then use rules in `spawn.json` to control when and how they spawn. For example,
let's make them spawn more on the surface and less in caves (but they can still spawn there). Let's
also say that we don't want to spawn any zombies in the first 5 days after starting the world. We have
to use "when": "onjoin" in these rules because `norestrictions` in `spawner.json`:

```json
[
  {
    "mob": "minecraft:zombie",
    "daycount": "lt(5)",
    "when": "onjoin",
    "result": "deny"
  },
  {
    "mob": "minecraft:zombie",
    "seesky": true,
    "when": "onjoin",
    "result": "default"
  },
  {
    "mob": "minecraft:zombie",
    "random": 0.8,
    "when": "onjoin",
    "result": "deny"
  }
]
```

Note. If you remove `norestrictions` then you can also use the default `position` check for `when` but in that
case you should probably use the result `allow` instead of `default` to bypass mob specific restrictions.

### Making a dangerous world after spawning a wither

As soon as a wither is spawned in the world we want to make the world more dangerous and start spawning wither skeletons.
First in `spawn.json` we detect if a wither is spawned and then we set the `wither` phase:

```json
[
  {
    "mob": "minecraft:wither",
    "when": "onjoin",
    "setphase": "wither",
    "result": "default"
  }
]
```

Then in `spawner.json` we start spawning wither skeletons as soon as the `wither` phase is set:

```json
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

### Replacing mobs

Usually, replacing the spawns of mob A with mob B does not require a literal one-for-one replacement. Deny mob A in
`spawn.json`, then add a rule for mob B to `spawner.json`. This is the simplest approach when you can describe the
desired location, rate, and other spawn conditions with In Control's normal conditions.

A real replacement is useful when mob A is created under very specific circumstances that would be difficult to
reproduce in `spawner.json`. In that case, let the original spawn reach a `spawn.json` rule, fire a custom event from
that rule, and use `events.json` to create mob B near the attempted spawn. Use `deny_with_actions` so that the custom
event still runs while mob A is denied.

Be as specific as possible about which original spawns are replaced. In particular, use `spawntype` when other ways
of creating mob A must continue to work.

#### Changing what a spawner spawns

In this example we change zombie spawners so that they spawn chickens instead:

In `spawn.json` we add a rule for spawns from zombies and send out a custom event called `chicken_instead`.
We use `deny_with_actions` as a result because we want to deny the spawn but still call the custom event action.

```json
  {
    "mob": "minecraft:zombie",
    "spawner": true,
    "customevent": "chicken_instead",
    "when": "onjoin",
    "result": "deny_with_actions"
  }
```

In `events.json` we add a rule for the custom event `chicken_instead` and we spawn a chicken instead of a zombie:

```json
  {
    "on": "custom",
    "parameters": {
      "name": "chicken_instead"
    },
    "conditions": {
      "dimension": "minecraft:overworld"
    },
    "spawn": {
      "mob": "minecraft:chicken",
      "mindistance": 0,
      "maxdistance": 2,
      "mincount": 1,
      "maxcount": 1,
      "attempts": 20,
      "norestrictions": true
    }
  }
```

#### Replacing village villagers while allowing curing

This example replaces villagers generated as part of a village with zombie villagers. It does not block every
villager: the `structure` spawn type selects villagers created during structure generation. A villager created by
curing a zombie villager has the `conversion` spawn type, so it does not match this rule and can still join the world.

In `spawn.json`, deny only structure-spawned villagers and fire a custom event:

```json
  {
    "mob": "minecraft:villager",
    "spawntype": "structure",
    "customevent": "zombie_villager_instead",
    "when": "onjoin",
    "result": "deny_with_actions"
  }
```

In `events.json`, handle that event by spawning one zombie villager near the denied villager:

```json
  {
    "on": "custom",
    "parameters": {
      "name": "zombie_villager_instead"
    },
    "conditions": {
      "dimension": "minecraft:overworld"
    },
    "spawn": {
      "mob": "minecraft:zombie_villager",
      "mindistance": 0,
      "maxdistance": 2,
      "mincount": 1,
      "maxcount": 1,
      "attempts": 20,
      "norestrictions": true
    }
  }
```

Do not replace this `spawntype` check with a blanket deny for `minecraft:villager`: that would also catch the
`conversion` spawn used when curing succeeds and remove the cured villager.

### Spawning wither skeletons as soon as too many diamond ore blocks are mined

First we define an event to count whenever a diamond ore block is broken. Add this to
`events.json`:

```json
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

Instead of this we could also have added a rule to `breakevents.json` to count the number of diamonds:

```json
[
  {
    "block": "minecraft:diamond_ore",
    "changenumber": "diamonds=+1"
  }
]
```

Then in `spawner.json` we add spawning of wither skeletons as soon as the number is high enough:

```json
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

## Scenario: Zombie apocalypse world

This example shows how to make a world where only zombies can spawn. For the first two days no zombies can spawn at all. After two days, zombies start spawning even on the sunlit surface (they get helmets so they don’t burn), but not inside player houses or other well‑lit places (we’ll use block light for that). After day 5 the zombies get stronger, and after day 10 they get even stronger. We’ll also set up a safe zone around world spawn that is always safe.
Note that this is just an example. There are many more possibilities and options provided by this mod. Also if you have a mod that makes zombies not burn in daylight you don't even have to use the helmets.

We’ll use phases.json, areas.json, spawner.json and spawn.json.

1) phases.json — keep track of time milestones we care about

:::info Note
These phases defined here keep track of the days that have passed. Keep in mind that In Control does NOT use the regular Minecraft
time for this but instead counts the number of night->day transitions. Use the 'incontrol days' command to view and set this.
:::

:::info Note
Because every phase uses 'mindaycount' as a condition it means that the 'after_day2' phase will also be active even if we are after day 5.
That's something that has to be taken into account in the future rules.
:::

The "safe_time" rule is the opposite of "after_day2" but it is used to make defining some rules easier. Not that 'maxdaycount' is not inclusive.

```json title="phases.json"
[
  {
    "name": "safe_time",
    "conditions": {
      "maxdaycount": 3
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

2) areas.json — define a safe zone around spawn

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

3) spawner.json — actively spawn zombies on the surface in daylight

With spawner.json we spawn zombies unrestricted (due to the "norestrictions" tag).
Note: the safe zone is enforced in spawn.json.
If the 'after_day10' phase is active the second rule in spawner.json will also fire which will add up to the total amount of spawns and
make zombies spawn faster and closer to the player. Note that the first rule will still be active then. Both rules will contribute
to spawning zombies after day 10.
The last rule is a special addition that also spawns even more zombies in mountains. This rule uses "and" for additional conditions
that are not part of the regular "conditions" block. This is just example, remove or modify as needed.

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

4) spawn.json — enforce “only zombies”, delay the apocalypse 2 days, keep houses safe, and scale difficulty over time

This example uses `norestrictions` in `spawner.json`. On 1.20.1 that bypasses the `position` check for these extra attempts. The `finalize` rules equip and strengthen zombies, then the `onjoin` rules decide which mobs may enter the world.

At `finalize`, rule #5 gives zombies extra health at night. Its `"continue": true` lets rules #6 through #8 supply a helmet and any additional boosts. The `after_day5` phase stays active during `after_day10`, so the stronger day 10 rule comes first.

At `onjoin`, In Control checks the first four rules in file order.

- Rule #1 denies all hostile mobs in the safe zone.
- Rule #2 denies zombies during the first two days.
- Rule #3 then allows zombies with block light 0 or 1. This includes daylight on the surface because the rule only checks block light.
- Rule #4 denies any remaining hostile mobs.

To check the safe zone, enable `/incontrol debug` before a zombie tries to spawn there. Run `/incontrol debug lastfail minecraft:zombie 1` to see the last attempt blocked by the safe-zone rule. In the [spawn report](./control-mods-20-debugging.md#read-a-report), you can see rules #5 and higher under `finalize` before `onjoin - denied by #1`. Run `/incontrol debug` again when finished.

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
