---
sidebar_position: 2
title: In Control examples library
sidebar_label: Examples library
toc_max_heading_level: 2
slug: /mods/control-mods/control-mods-20-examples
---

# Examples library

Browse rules for Minecraft 1.20.1 and newer by goal. For a first configuration, try [Common recipes](./control-mods-20-recipes.md). To build and test a scenario across several files, see [Projects](./control-mods-20-projects.md).

## Find an example

| Goal | Examples |
|---|---|
| Track world state | [Safe area](#using-areas-for-safe-spawn) · [Time-based phases](#phases-for-time-control) · [KubeJS server data](#kubejs-server-persistent-data-conditions) |
| Restrict where mobs spawn | [Plains only](#spawns-allow-only-in-plains-biome) · [No passive mobs in a dimension](#spawn-prevent-all-passive-mobs-in-a-dimension) · [Height and ground block](#spawn-allow-based-on-height) |
| Limit which mobs spawn | [Keep eggs and commands working](#spawn-prevent-all-hostile-mob-spawns-but-allow-spawn-eggs-and-summon) · [Limit zombie numbers](#spawn-prevent-too-many-zombies) · [Allow selected mobs](#spawn-allow-some-specific-mobs-only) |
| Change mobs and rewards | [Strength and equipment](#spawn-beefed-up-mobs) · [Loot](#loot-examples) · [Player effects](#effect-examples) |
| Interact with blocks and entities | [Block breaking](#break-events) · [Left clicks](#left-click-examples) · [Right clicks](#right-click-examples) · [Two-step entity repair](#repair-an-entity-in-two-steps) |
| Respond to changes in the world | [Siege announcements](#announce-the-start-and-end-of-a-siege) · [Daily bounty pool](#refill-a-daily-bounty-pool) |
| Cross area boundaries | [Solo relic hunt](#escape-with-a-relic-in-single-player) · [Multiplayer crypt](#open-a-crypt-on-entry-and-reset-it-on-exit) |
| Give players feedback | [Kill counter in chat or on the action bar](#show-a-private-kill-counter) · [Particles and sound on block break](#mark-a-broken-block-with-particles) |
| Spawn mobs after an event | [Chickens when a cow dies](#events-spawn-chickens-when-a-cow-is-killed) · [Wither skeletons when mining ore](#events-spawn-wither-skeleton-when-diamond-ore-is-broken) |
| Add spawn attempts | [Villagers in water](#spawner-spawn-villagers-in-water) · [More hostiles after day 20](#spawner-increase-hostile-mob-spawns-after-day-20) · [More zombies](#getting-zombies-to-spawn-more) |
| Refine desert spawns | [Extra mobs in deserts](#spawner-advanced-example-extra-mobs-in-deserts) · [Surface only, outside villages](#spawner-extra-mobs-in-deserts-on-the-surface-but-not-in-villages) |
| Replace mobs | [Choose a replacement method](#replacing-mobs) · [Change a mob spawner](#changing-what-a-spawner-spawns) · [Replace villagers and preserve curing](#replacing-village-villagers-while-allowing-curing) |
| Build a project | [A more dangerous world after the Wither](./control-mods-20-projects.md#the-wither-awakens) · [A mining threshold](./control-mods-20-projects.md#the-price-of-diamonds) · [Zombie apocalypse](./control-mods-20-projects.md#zombie-apocalypse) |

:::tip Before testing
Some examples show a whole rule file in square brackets. Others show one rule in braces to add to your existing list. Check supported files with the [Control Validator](/control-validator), save, and run [`/incontrol reload`](../reference/control-mods-20.md#commands). Test the spawn source described in the example. Spawn eggs skip the ordinary [`position`](../reference/control-mods-20.md#ic-position) check.
:::

## Areas, phases, and server data

### Using areas for safe spawn

Define a box around spawn in [`areas.json`](../reference/control-mods-20.md#areas). The coordinates mark the center and `dimx`, `dimy` and `dimz` give the distance to each side.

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

In [`spawn.json`](../reference/control-mods-20.md#spawnjson), use the [`area`](../reference/control-mods-20.md#areas) condition to deny hostile mobs at the [`onjoin`](../reference/control-mods-20.md#ic-onjoin) stage inside that box.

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

Define a [phase](../reference/control-mods-20.md#phase-system) that becomes active on day 10. The [`mindaycount`](../reference/control-mods-20.md#day-intervals) condition includes day 10 and all later days.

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

For a repeating ten-day cycle, use [`daycount`](../reference/control-mods-20.md#day-intervals) with [`repeat`](../reference/control-mods-20.md#numeric-expressions). The first phase covers days 0 and 1 of each cycle, the next covers days 2 and 3, and the third covers days 4 and 5. A rule in [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) can then select mobs by phase.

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

The optional [`kubejs`](../reference/control-mods-20.md#kubejs-server-persistent-data) condition reads top-level values from KubeJS's `server.persistentData`. Values placed only in KubeJS's `global` object do not match. This complete [`spawn.json`](../reference/control-mods-20.md#spawnjson) rule matches only when all three persistent-data values have compatible types and values.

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

In [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson), put [`kubejs`](../reference/control-mods-20.md#kubejs-server-persistent-data) inside [`conditions.and`](../reference/control-mods-20.md#ic-and) or [`conditions.not`](../reference/control-mods-20.md#ic-not). Every condition in `and` must match. A match in `not` rejects the candidate. Here, `Amount` must be at least `5` and `Disabled` must not be `true`.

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

Check the [KubeJS condition reference](../reference/control-mods-20.md#kubejs-server-persistent-data) for the accepted value types, numeric operators, and supported rule files.

## Spawn rules

### Spawns: allow only in plains biome

The following examples use [`spawn.json`](../reference/control-mods-20.md#spawnjson).

The first rule checks the [`biome`](../reference/control-mods-20.md#ic-biome) and uses [`allow`](../reference/control-mods-20.md#results-and-rule-order) for plains. The second rule denies every remaining spawn attempt that reaches the [`position`](../reference/control-mods-20.md#ic-position) stage.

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

The [`onjoin`](../reference/control-mods-20.md#ic-onjoin) stage also checks mobs created by spawn eggs and `/summon`. Put the [`spawntype`](../reference/control-mods-20.md#ic-spawntype) exceptions first so they match before the general [`hostile`](../reference/control-mods-20.md#ic-hostile) denial. The [`default`](../reference/control-mods-20.md#results-and-rule-order) result lets those mobs through this rule.

The list below allows `mob_summoned` and `spawn_egg`. To allow `/summon` on Minecraft 1.20.1, include `command` in that list as well.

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

Use [`mincount`](../reference/control-mods-20.md#mob-counter) to deny further zombie spawns once the count reaches 10.

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "mincount": 10,
    "result": "deny"
  }
]
```

To count all hostile mobs together, use the object form of [`mincount`](../reference/control-mods-20.md#mob-counter) with `hostile` set to `true`. The [`mob`](../reference/control-mods-20.md#ic-mob) condition still limits the denial to zombies.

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

To deny zombies regardless of the count, keep just the mob check and the [`deny`](../reference/control-mods-20.md#results-and-rule-order) result. This rule runs at the default [`position`](../reference/control-mods-20.md#ic-position) stage.

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
    "result": "deny"
  }
]
```

Use [`onjoin`](../reference/control-mods-20.md#ic-onjoin) for a broader check that also catches zombies from mob spawners.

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

Combine [`passive`](../reference/control-mods-20.md#ic-passive) with [`dimension`](../reference/control-mods-20.md#ic-dimension) to block passive mobs as they join one dimension. The [`onjoin`](../reference/control-mods-20.md#ic-onjoin) check also applies when saved mobs load.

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

Use [`mob`](../reference/control-mods-20.md#ic-mob) for the list of creepers and skeletons, then check [`passive`](../reference/control-mods-20.md#ic-passive) separately. The [first matching rule](../reference/control-mods-20.md#results-and-rule-order) wins, so the final denial only catches the remaining mobs.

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

The [`minheight`](../reference/control-mods-20.md#ic-minheight) rule blocks hostile mobs at Y = 50 and above. The next rule uses [`maxheight`](../reference/control-mods-20.md#ic-maxheight) and a [block filter](../reference/control-mods-20.md#block-filters) to allow remaining attempts on stone or cobblestone at Y = 50 and below. Everything else is denied.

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

At [`finalize`](../reference/control-mods-20.md#ic-finalize), [`seesky`](../reference/control-mods-20.md#ic-seesky) separates exposed spawn positions from covered ones. The first two rules boost [health, damage and speed](../reference/control-mods-20.md#spawn-and-summonaid) for exposed hostiles. Zombies and skeletons also get a helmet with [`armorhelmet`](../reference/control-mods-20.md#ic-armorhelmet). Under cover, zombies have a 10% chance to spawn with half health and an invisibility [effect](../reference/control-mods-20.md#ic-potion).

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

Use [`healthmultiply`](../reference/control-mods-20.md#ic-healthmultiply) to double a zombie's health and [`nbt`](../reference/control-mods-20.md#ic-spawn-nbt) to change its jump strength during [`finalize`](../reference/control-mods-20.md#ic-finalize).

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

## Loot and player effects

### Loot examples

These examples use [`loot.json`](../reference/control-mods-20.md#loot-control), where every matching rule runs.

First [`remove`](../reference/control-mods-20.md#loot-control) the blaze rods. Add them back only for a player kill in the specified [`structure`](../reference/control-mods-20.md#ic-structure). The [`itemcount`](../reference/control-mods-20.md#loot-control) ranges increase with the Looting level.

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

Use [`helditem`](../reference/control-mods-20.md#item-filters) to restore the nether star only when a player kills the Wither with a stick.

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

Use the [loot action `nbt`](../reference/control-mods-20.md#loot-control) to add enchantment data to a diamond sword dropped by a zombie.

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

In [`effects.json`](../reference/control-mods-20.md#effects), [`timeout`](../reference/control-mods-20.md#effects) sets the number of ticks between checks.

The [`seesky`](../reference/control-mods-20.md#ic-seesky) check poisons players exposed to the sky in the Overworld. The other rules set players on fire in the Nether and apply Slowness while they hold a stone tool listed in [`helditem`](../reference/control-mods-20.md#item-filters).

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

The [`energy`](../reference/control-mods-20.md#ic-energy) filter checks the power cell under the player. When it stores more than 10,000 energy, the [`damage`](../reference/control-mods-20.md#ic-damage) action hurts the player.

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

With `look` enabled, [`blockoffset`](../reference/control-mods-20.md#ic-blockoffset) checks the block the player is looking at. Looking at lava sets the player on fire.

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

## Block and entity interactions

### Break Events

These examples use [`breakevents.json`](../reference/control-mods-20.md#break-and-place) to control what happens when a player breaks a block.


Check [`playerhelditem`](../reference/control-mods-20.md#ic-playerhelditem) for an iron pickaxe and use [`deny`](../reference/control-mods-20.md#break-and-place) to prevent the player from mining diamond ore with it.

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

Add a [`damage` filter](../reference/control-mods-20.md#item-filters) to reject iron pickaxes that have taken at least one point of damage.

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

The first rule checks the pickaxe's [`nbt`](../reference/control-mods-20.md#item-filters) for a specific enchantment. The second [denies the break](../reference/control-mods-20.md#break-and-place) if the first rule did not match.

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

Set [`random`](../reference/control-mods-20.md#ic-random) to `0.5` for a 50% chance to [`give`](../reference/control-mods-20.md#ic-give) an extra diamond when the player mines diamond ore with a diamond pickaxe.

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

Left-click dirt with an empty hand to [remove it](../reference/control-mods-20.md#choose-what-happens) and [drop its normal loot](../reference/control-mods-20.md#choose-what-happens). Left-click a sheep with a stick to set its maximum and current health to 16 using [`attributes`](../reference/control-mods-20.md#choose-what-happens) and [`nbt`](../reference/control-mods-20.md#choose-what-happens). The sheep takes no damage from the click.

This file uses the health attribute ID for 1.20.1 and 1.21.1. On 26.2 and 26.3, change `minecraft:generic.max_health` to `minecraft:max_health`. See the [click rule version table](../reference/control-mods-20.md#left-click-and-right-click).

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

Both rules use [`"result":"deny"`](../reference/control-mods-20.md#choose-what-happens) so the actions replace normal mining or attacking. To run an action and let the attack continue, use `"result":"default"`.

### Right click examples

Right-click sand with a stick to turn it into glass with [`setblock`](../reference/control-mods-20.md#choose-what-happens). The [`consume`](../reference/control-mods-20.md#choose-what-happens) action takes one stick. Add [`"dropblock":true`](../reference/control-mods-20.md#choose-what-happens) to drop the original sand as well.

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

To spend a stick from the off hand, add [`"hand":"off"`](../reference/control-mods-20.md#choose-the-target-and-hand) to the rule and leave your main hand empty. Minecraft must try the off hand for the rule to run.

On **1.20.1 and 1.21.1**, these rules edit a barrel's [`nbt`](../reference/control-mods-20.md#choose-what-happens) in place and keep its inventory. Right-click with an empty main hand to set the lock. Right-click with a tripwire hook to clear it. The [`matchnbt`](../reference/control-mods-20.md#choose-the-target-and-hand) check leaves barrels with other lock names alone when using the hook.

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

On **26.2 and 26.3**, the lock format changed. To try a simple [`nbt` edit](../reference/control-mods-20.md#choose-what-happens) on these versions, use just the first rule and replace `"nbt":{"Lock":"Workshop"}` with `"nbt":{"CustomName":"Workshop"}` to name the barrel.

The following chest rules use the [`playerhelditem`](../reference/control-mods-20.md#choose-the-target-and-hand) condition. A player can open a chest only with a stick in the main hand.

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

To let players open the chest without holding a stick, add a [`contains`](../reference/control-mods-20.md#ic-contains) check. The [`count` filter](../reference/control-mods-20.md#item-filters) looks for a stack of more than ten sticks inside the chest.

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

Right-click an iron golem with **two copper ingots**, then with **one redstone dust**. The [`consume`](../reference/control-mods-20.md#choose-what-happens) action takes the materials at each step. The second step restores the golem to 100 health. Each golem remembers its own progress across saves, so another player can finish the job. See the [click rule reference](../reference/control-mods-20.md#left-click-and-right-click) for supported versions.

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

Try redstone first or hold just one copper ingot. Neither action should cost anything. After the copper step, try copper again. The [`notentitydata`](../reference/control-mods-20.md#choose-the-target-and-hand) checks prevent a second charge when the `frame` or `repaired` flag is already set. This example allows one repair per golem, even if it takes damage later.

**Adapting the repair to a modded entity.** Replace the [entity ID](../reference/control-mods-20.md#choose-the-target-and-hand) and materials. The [`setentitydata`](../reference/control-mods-20.md#choose-what-happens) action records progress for your rules. The [`nbt`](../reference/control-mods-20.md#choose-what-happens) action performs the actual repair here. Compare the target's saved data before and after a normal repair to find the field to change in place of `Health`. For repeatable repairs, reset both flags to `false` when the target breaks again.

To inspect the nearest golem, run `/data get entity @e[type=minecraft:iron_golem,sort=nearest,limit=1]`. To see just its progress after the first step, append a space and the path for your loader.

| Loader | Path for `/data get entity` |
|---|---|
| Forge | `ForgeData.incontrol` |
| NeoForge | `NeoForgeData.incontrol` |
| Fabric | `"fabric:attachments"."incontrol:click_data"` |

Use the same [`entitydata`](../reference/control-mods-20.md#choose-the-target-and-hand) conditions on every loader. The paths in this table are only for inspecting saved data.

## Event examples

Each example below works independently. To combine examples, put their rule objects in a single array in [`config/incontrol/events.json`](../reference/control-mods-20.md#events). Save all the files for the example and run [`/incontrol reload`](../reference/control-mods-20.md#commands). See the lists of [triggers](../reference/control-mods-20.md#event-triggers) and [actions](../reference/control-mods-20.md#event-actions) for the available options.

### Announce the start and end of a siege

Use [`phase_changed`](../reference/control-mods-20.md#phase-changes) to send a [`message`](../reference/control-mods-20.md#messages) when a siege begins and an all-clear when it ends. The first rule also plays a [horn](../reference/control-mods-20.md#sounds) at each listener's position, including players in other dimensions.

```json title="events.json"
[
  {
    "on": "phase_changed",
    "parameters": {"phase": "siege", "active": true},
    "message": {"to": "all", "text": "The siege has begun!"},
    "sound": {"to": "all", "id": "minecraft:event.raid.horn", "volume": 64}
  },
  {
    "on": "phase_changed",
    "parameters": {"phase": "siege", "active": false},
    "message": {"to": "all", "text": "The siege is over."}
  }
]
```

Minecraft scales the raid horn recordings by `0.01`, so this example uses the same volume as a vanilla raid, `64`. To test the horn by itself, run `/playsound minecraft:event.raid.horn master @s ~ ~ ~ 64 1` in chat. For other sounds, start with the default volume of `1`.

For a quick test, leave `siege` out of [`phases.json`](../reference/control-mods-20.md#phase-system) and run [`/incontrol setphase siege`](../reference/control-mods-20.md#commands) twice, then [`/incontrol clearphase siege`](../reference/control-mods-20.md#commands). You should hear the horn once and see two messages. The same rules also work with an automatically controlled phase.

### Escape with a relic in single-player

Walk into the room, reach the altar in the center, then get back outside. If you leave early, you get a message saying you came out empty-handed. If you found the relic, you hear a bell and receive an amethyst shard.

Define two nested [areas](../reference/control-mods-20.md#areas). The room is seven blocks across. The altar is the single column at its center. You can try this on flat ground without building anything. If you move the room, change the center of **both** boxes together.

```json title="areas.json"
[
  {
    "name": "relic_room",
    "dimension": "minecraft:overworld",
    "type": "box",
    "x": 110, "y": 65, "z": 100,
    "dimx": 3, "dimy": 2, "dimz": 3
  },
  {
    "name": "relic_altar",
    "dimension": "minecraft:overworld",
    "type": "box",
    "x": 110, "y": 65, "z": 100,
    "dimx": 0, "dimy": 2, "dimz": 0
  }
]
```

The first [`area_entered`](../reference/control-mods-20.md#area-entered) rule resets the [number](../reference/control-mods-20.md#event-number) `relic_found` to zero. Stepping onto the altar changes it to one. The [number condition](../reference/control-mods-20.md#event-conditions) prevents a second pickup during the same visit.

When you leave the room, [`area_left`](../reference/control-mods-20.md#area-left) checks that number to decide which ending you get. The [`sound`](../reference/control-mods-20.md#sounds) goes to the departing player, and the [`command`](../reference/control-mods-20.md#event-command) gives that player the reward.

The [direct reset](../reference/control-mods-20.md#changing-a-counter) below requires the [minimum build for your Minecraft version and loader](../reference/control-mods-20.md#version-notes) or later. On builds without the fix, use `"value": "*0"` in the first rule.

```json title="events.json"
[
  {
    "on": "area_entered",
    "parameters": {"area": "relic_room"},
    "number": {"name": "relic_found", "value": "0"},
    "message": "Find the relic at the center, then escape!"
  },
  {
    "on": "area_entered",
    "parameters": {"area": "relic_altar"},
    "conditions": {"number": {"name": "relic_found", "expression": "eq(0)"}},
    "number": {"name": "relic_found", "value": "+1"},
    "message": "You found the relic. Get out!"
  },
  {
    "on": "area_left",
    "parameters": {"area": "relic_room"},
    "conditions": {"number": {"name": "relic_found", "expression": "eq(0)"}},
    "message": "You left empty-handed."
  },
  {
    "on": "area_left",
    "parameters": {"area": "relic_room"},
    "conditions": {"number": {"name": "relic_found", "expression": "eq(1)"}},
    "message": "You escaped with the relic!",
    "sound": {"id": "minecraft:block.bell.use", "to": "actor"},
    "command": ["give @s minecraft:amethyst_shard 1"]
  }
]
```

**Try both endings.** With the coordinates above, keep your feet at Y = 65 and walk along Z = 100 in the Overworld.

1. Start outside at X = 106 and run [`/incontrol reload`](../reference/control-mods-20.md#commands). The first check records your position silently. Run [`/incontrol viewarea relic_room`](../reference/control-mods-20.md#preview-an-area) to see the room boundary.
2. Walk to X = 107, then back to 106. You should see the objective and the empty-handed message.
3. Walk in again. Run `/incontrol viewarea relic_altar` to switch the outline to the single column at X = 110. Step onto the altar, off it and back on. The pickup message appears only once.
4. Walk out to X = 114. You should hear the bell and receive one shard.

Each visit resets the challenge, so you can earn another shard on the next run. Use this version in single-player because `relic_found` is shared across the save.

### Open a crypt on entry and reset it on exit

You can test the first arrival and last departure alone. To hear the bell on your own, change [`"playersafter": 2`](../reference/control-mods-20.md#entering-and-leaving-areas) to `"playersafter": 1`. For a challenge with two different endings, try the [solo relic hunt](#escape-with-a-relic-in-single-player).

First define a [box](../reference/control-mods-20.md#areas) in the Overworld. Adjust the center to a place you can reach. The coordinates below include every block from x = 98 through 102, y = 63 through 67 and z = 98 through 102.

```json title="areas.json"
[
  {
    "name": "crypt",
    "dimension": "minecraft:overworld",
    "type": "box",
    "x": 100, "y": 65, "z": 100,
    "dimx": 2, "dimy": 2, "dimz": 2
  }
]
```

The [`area_entered`](../reference/control-mods-20.md#area-entered) rule for the first arrival [activates `crypt_active`](../reference/control-mods-20.md#event-phase). Every visitor gets a private [welcome](../reference/control-mods-20.md#messages). When the [player count](../reference/control-mods-20.md#entering-and-leaving-areas) reaches two on entry, both occupants hear the [bell](../reference/control-mods-20.md#sounds). The [`area_left`](../reference/control-mods-20.md#area-left) rule clears the phase on the last departure and tells players in the Overworld that the crypt has closed.

```json title="events.json"
[
  {
    "on": "area_entered",
    "parameters": {"area": "crypt", "first": true},
    "phase": {"names": "crypt_active"}
  },
  {
    "on": "area_entered",
    "parameters": {"area": "crypt"},
    "message": "Welcome to the crypt, {actor}."
  },
  {
    "on": "area_entered",
    "parameters": {"area": "crypt", "playersafter": 2},
    "sound": {"id": "minecraft:block.bell.use", "to": "area:crypt", "source": "block"}
  },
  {
    "on": "area_left",
    "parameters": {"area": "crypt", "last": true},
    "phase": {"names": "crypt_active", "set": false},
    "message": {"to": "dimension", "text": "The crypt has closed."}
  }
]
```

Start outside the box when you reload. Walk in one at a time, then leave one at a time. Check [`/incontrol phases`](../reference/control-mods-20.md#commands) after each crossing. The phase stays active until the last player leaves. The final message goes to the dimension because the [area audience](../reference/control-mods-20.md#audience-and-position) is empty by then.

### Refill a daily bounty pool

The first [`day_started`](../reference/control-mods-20.md#start-of-a-new-day) rule resets a [shared number](../reference/control-mods-20.md#event-number) to ten every morning. The second uses [`daycount`](../reference/control-mods-20.md#day-intervals) to add five every seventh day before displaying the total in a [`message`](../reference/control-mods-20.md#messages).

The [direct assignment](../reference/control-mods-20.md#changing-a-counter) below requires the [minimum build for your Minecraft version and loader](../reference/control-mods-20.md#version-notes) or later. On builds without the fix, use `"value": "*0+10"` in the first rule.

```json title="events.json"
[
  {
    "on": "day_started",
    "number": {"name": "bounties", "value": "10"}
  },
  {
    "on": "day_started",
    "parameters": {"daycount": 7},
    "number": {"name": "bounties", "value": "+5"},
    "message": {"to": "all", "text": "Day {day}! {number:bounties} bounties available."}
  }
]
```

In a test world, run [`/incontrol days 6`](../reference/control-mods-20.md#commands), then `/time set night`. Wait until night and sleep or run `/time set day`. You should see 15 bounties on day 7. Check [`/incontrol numbers`](../reference/control-mods-20.md#commands) after the next dawn to see the pool return to 10. For a bonus on day 7 alone, use [`"daycount": "eq(7)"`](../reference/control-mods-20.md#day-intervals).

### Show a private kill counter

This [`mob_killed`](../reference/control-mods-20.md#mob-killed) rule counts player kills of zombies across the whole save. Only the killer sees the [updated total](../reference/control-mods-20.md#event-number) above the hotbar. The [`message`](../reference/control-mods-20.md#messages) defaults to the [actor](../reference/control-mods-20.md#audience-and-position), even if another player is closer to the zombie.

```json title="events.json"
[
  {
    "on": "mob_killed",
    "parameters": {"mob": "minecraft:zombie", "player": true},
    "number": {"name": "zombies", "value": "+1"},
    "message": {"text": "Group zombie kills: {number:zombies}", "actionbar": true}
  }
]
```

For a [translated chat message](../reference/control-mods-20.md#messages), use the following version **instead**. Each client looks up the key in its active language. The two strings in `with` fill the first and second slots in the translation.

```json title="events.json"
[
  {
    "on": "mob_killed",
    "parameters": {"mob": "minecraft:zombie", "player": true},
    "number": {"name": "zombies", "value": "+1"},
    "message": {
      "translate": "examplepack.zombie_kill",
      "with": ["{actor}", "{number:zombies}"]
    }
  }
]
```

Add this language file to the players' resource pack. You can supply the same key in other languages.

```json title="assets/examplepack/lang/en_us.json"
{
  "examplepack.zombie_kill": "%1$s defeated a zombie. Group total: %2$s."
}
```

### Mark a broken block with particles

When a player mines diamond ore, the [`block_broken`](../reference/control-mods-20.md#block-broken) rule plays a [chime](../reference/control-mods-20.md#sounds) only for the miner. Nearby players see [sparks](../reference/control-mods-20.md#particles) at the broken block.

```json title="events.json"
[
  {
    "on": "block_broken",
    "parameters": {"block": "minecraft:diamond_ore"},
    "sound": {
      "id": "minecraft:block.amethyst_block.chime",
      "to": "actor",
      "volume": 5,
      "pitch": 1.25
    },
    "particle": {
      "id": "minecraft:crit",
      "at": "origin",
      "count": 16,
      "offset": [0, 0.25, 0],
      "spread": [0.3, 0.2, 0.3],
      "speed": 0.1
    }
  }
]
```

Minecraft multiplies the amethyst chime's volume by `0.2` in the default resource pack, so `5` brings it to full volume. Use `/playsound minecraft:block.amethyst_block.chime master @s ~ ~ ~ 5 1.25` to hear it on its own. If breaking the ore drowns it out, try `minecraft:block.note_block.pling` at volume `1`.

Try this with another player standing next to the ore. To make the sparks private too, add [`"to": "actor"`](../reference/control-mods-20.md#audience-and-position) inside [`particle`](../reference/control-mods-20.md#particles) and keep [`"at": "origin"`](../reference/control-mods-20.md#audience-and-position).

### Events: spawn chickens when a cow is killed

When a player kills a cow in the Overworld, the [`mob_killed`](../reference/control-mods-20.md#mob-killed) rule has a [30% chance](../reference/control-mods-20.md#event-conditions) to try to [`spawn`](../reference/control-mods-20.md#event-spawn) two or three chickens near the cow.

```json title="events.json"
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

When a player breaks diamond ore in the Overworld, the [`block_broken`](../reference/control-mods-20.md#block-broken) rule has a [30% chance](../reference/control-mods-20.md#event-conditions) to try to [`spawn`](../reference/control-mods-20.md#event-spawn) a wither skeleton within two blocks of the ore.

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

## Spawners and spawn replacements

### Spawner: spawn villagers in water

The [`inwater`](../reference/control-mods-20.md#ic-inwater) condition places the villagers in water near the player. Set [`groupdistance`](../reference/control-mods-20.md#ic-amount) inside [`amount`](../reference/control-mods-20.md#ic-amount) to keep each group close together.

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

Use a [`phase`](../reference/control-mods-20.md#phase-system) to add hostile spawn attempts in the Overworld starting on day 20.

In [`phases.json`](../reference/control-mods-20.md#phase-system), set [`mindaycount`](../reference/control-mods-20.md#day-intervals) to 20.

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

In [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson), [`mobsfrombiome`](../reference/control-mods-20.md#ic-mobsfrombiome) selects monsters from the biome's spawn list and [`maxhostile`](../reference/control-mods-20.md#ic-maxhostile) limits the total number of hostile mobs.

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

Use [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) to add attempts for skeletons and zombies. The [`maxthis`](../reference/control-mods-20.md#ic-maxthis) limit applies separately to each mob type, so the spawner can reach 100 skeletons and 100 zombies.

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

To confine the extra spawns to deserts, you might try this [`biome`](../reference/control-mods-20.md#ic-biome) check in [`spawn.json`](../reference/control-mods-20.md#spawnjson).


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

The first rule lets desert spawns proceed. The second denies zombies and skeletons everywhere else in the Overworld, including ordinary vanilla spawns. Narrow that denial with the [`incontrol`](../reference/control-mods-20.md#ic-incontrol) condition.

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

Now the second rule only denies mobs added by the In Control spawner. Vanilla spawns keep their usual behavior.

### Spawner: extra mobs in deserts on the surface but not in villages

In [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson), use [`and`](../reference/control-mods-20.md#ic-and) to require both a desert biome and sky access. Use [`not`](../reference/control-mods-20.md#ic-not) with [`structuretags`](../reference/control-mods-20.md#ic-structuretags) to exclude villages. These checks run in the spawner itself, so this version needs no extra rules in `spawn.json`.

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

Add extra zombie attempts in [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson). Set [`maxthis`](../reference/control-mods-20.md#ic-maxthis) to 200 to limit their numbers. With [`norestrictions`](../reference/control-mods-20.md#ic-norestrictions), the spawner can also place zombies in daylight.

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

Use [`onjoin`](../reference/control-mods-20.md#ic-onjoin) in [`spawn.json`](../reference/control-mods-20.md#spawnjson) because [`norestrictions`](../reference/control-mods-20.md#ic-norestrictions) bypasses the usual position check on 1.20.1. The [`daycount`](../reference/control-mods-20.md#day-intervals) expression blocks zombies for the first five days. After that, the [`seesky`](../reference/control-mods-20.md#ic-seesky) rule lets surface zombies through before the last rule denies 80% of the remaining attempts.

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

If you remove [`norestrictions`](../reference/control-mods-20.md#ic-norestrictions), you can use the default [`position`](../reference/control-mods-20.md#ic-position) stage for [`when`](../reference/control-mods-20.md#spawnjson). At that stage, compare [`allow` and `default`](../reference/control-mods-20.md#results-and-rule-order) to decide which vanilla checks should still apply.

### Replacing mobs

For a simple replacement, deny mob A in [`spawn.json`](../reference/control-mods-20.md#spawnjson) and add a rule for mob B to [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson). This works when you can describe the desired location, rate and other spawn conditions directly.

For a replacement tied to a specific spawn attempt, fire a [custom event](../reference/control-mods-20.md#custom-event) from the original rule. Use [`deny_with_actions`](../reference/control-mods-20.md#results-and-rule-order) so the event still runs when the rule denies mob A. In [`events.json`](../reference/control-mods-20.md#events), use [`spawn`](../reference/control-mods-20.md#event-spawn) to create mob B near the original position.

Use [`spawntype`](../reference/control-mods-20.md#ic-spawntype) to limit the replacement to one source and keep other ways of creating mob A working.

#### Changing what a spawner spawns

This example changes zombie spawners so that they produce chickens.

In [`spawn.json`](../reference/control-mods-20.md#spawnjson), check [`spawner`](../reference/control-mods-20.md#ic-spawner) at the [`onjoin`](../reference/control-mods-20.md#ic-onjoin) stage. Use [`deny_with_actions`](../reference/control-mods-20.md#results-and-rule-order) to deny the zombie while still firing the [`customevent`](../reference/control-mods-20.md#ic-customevent) named `chicken_instead`.

```json
  {
    "mob": "minecraft:zombie",
    "spawner": true,
    "customevent": "chicken_instead",
    "when": "onjoin",
    "result": "deny_with_actions"
  }
```

In [`events.json`](../reference/control-mods-20.md#events), match the name with [`custom`](../reference/control-mods-20.md#custom-event) and use [`spawn`](../reference/control-mods-20.md#event-spawn) to create a chicken.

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

Use [`spawntype`](../reference/control-mods-20.md#ic-spawntype) to replace villagers generated as part of a village. The rule matches `structure` spawns. Curing a zombie villager creates a villager with the `conversion` spawn type, so the cured villager can still join the world.

In [`spawn.json`](../reference/control-mods-20.md#spawnjson), use [`deny_with_actions`](../reference/control-mods-20.md#results-and-rule-order) at [`onjoin`](../reference/control-mods-20.md#ic-onjoin) to deny only structure-spawned villagers and fire a [`customevent`](../reference/control-mods-20.md#ic-customevent).

```json
  {
    "mob": "minecraft:villager",
    "spawntype": "structure",
    "customevent": "zombie_villager_instead",
    "when": "onjoin",
    "result": "deny_with_actions"
  }
```

In [`events.json`](../reference/control-mods-20.md#events), handle that [custom event](../reference/control-mods-20.md#custom-event) by [spawning](../reference/control-mods-20.md#event-spawn) one zombie villager near the denied villager.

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

Keep the [`spawntype`](../reference/control-mods-20.md#ic-spawntype) check when adapting this example. A blanket denial for `minecraft:villager` would also remove the cured villager.

## Multi-file projects

### Making a dangerous world after spawning a wither

Use [`setphase`](../reference/control-mods-20.md#ic-setphase) in [`spawn.json`](../reference/control-mods-20.md#spawnjson) to remember that a Wither has appeared. A rule in [`spawner.json`](../reference/control-mods-20.md#custom-spawner-system-spawnerjson) checks the phase before adding wither skeletons to the Overworld. [Build and test the Wither project](./control-mods-20-projects.md#the-wither-awakens).

### Spawning wither skeletons as soon as too many diamond ore blocks are mined

Count ore with a [`block_broken`](../reference/control-mods-20.md#block-broken) event and enable a spawner when the [total](../reference/control-mods-20.md#number-system) passes 100. [Build and test the mining project](./control-mods-20-projects.md#the-price-of-diamonds).

### Scenario: Zombie apocalypse world

Combine day-based [phases](../reference/control-mods-20.md#phase-system), a protected [area](../reference/control-mods-20.md#areas), daylight spawns and [equipment rules](../reference/control-mods-20.md#spawn-and-summonaid). [Follow the four-file zombie apocalypse project](./control-mods-20-projects.md#zombie-apocalypse).
