---
sidebar_position: 2
title: In Control technical reference
sidebar_label: Technical reference
slug: /mods/control-mods/control-mods-20
---

import Anchor from "@docusaurus/Link"

# In Control technical reference

This manual covers the JSON files and commands in [In Control](https://www.curseforge.com/minecraft/mc-mods/in-control) for Minecraft 1.20.1 and newer. For a first configuration, see [Getting started](../control-mods-20-getting-started.md).

## Choose your path

| Topic | Reference |
|---|---|
| Using In Control | [FAQ](#common-questions-faq) · [Version notes](#version-notes) · [Commands](#commands) |
| Writing a rule | [Rule files](#rule-files) · [Rule structure](#rule-structure) · [Conditions](#conditions) · [Actions](#actions) |
| Matching values | [Expressions](#expressions) · [Day intervals](#day-intervals) · [Item filters](#item-filters) · [Block filters](#block-filters) · [Mob counter](#mob-counter) |
| Mob spawning | [Spawn checks](#spawnjson) · [Results and rule order](#results-and-rule-order) · [Custom spawner](#custom-spawner-system-spawnerjson) · [AI](#ai-system) |
| Drops and players | [Loot](#loot-control) · [Experience](#experience) · [Effects](#effects) |
| Interactions | [Breaking and placing blocks](#break-and-place) · [Left and right clicks](#left-click-and-right-click) |
| World state | [Phases](#phase-system) · [Numbers](#number-system) · [Areas](#areas) · [Events](#events) |

See the [condition table](./control-mods-20-table.md) to check which fields a file accepts. To investigate a rule in game, use [Debugging mob spawns](./control-mods-20-debugging.md) or [Troubleshooting](./control-mods-20-troubleshooting.md).

## Common Questions (FAQ)

These answers apply to Minecraft 1.20.1 and newer. Follow the links for detailed explanations and complete configurations.

### How can I add spawns using `spawn.json`?

Use `spawner.json` to create extra spawn attempts. `spawn.json` filters or modifies attempts that are already happening; it cannot add them by itself. See [how the two files work together](./control-mods-20-concepts.md#spawnjson-and-spawnerjson-solve-different-problems).

### Why does my `spawn.json` allow rule do nothing?

An `allow` result can bypass restrictions on an existing attempt, but it does not make Minecraft try to spawn that mob. To add a mob to a biome or increase its numbers, start with `spawner.json`. See [the explanation of spawn attempts](./control-mods-20-concepts.md#spawnjson-and-spawnerjson-solve-different-problems) and [what the different results mean](./control-mods-20-concepts.md#results).

### Why can't I control mobs from a particular mod?

Some modded mobs do not trigger the usual spawn-position checks. Try `"when": "onjoin"` in `spawn.json` to check them when they enter the world. See [the spawn lifecycle](./control-mods-20-concepts.md#the-spawn-lifecycle) for the available stages and their effects.

### Why do my allow and deny rules ignore my exception?

For most rule files, the first matching rule wins. Put specific exceptions before broad denial rules, and remember that `spawn.json` checks rule order separately for each `when` stage. See [rule order](./control-mods-20-concepts.md#rules-are-checked-from-top-to-bottom) and the [recipe for permitting selected hostile mobs](../examples/control-mods-20-recipes.md#permit-only-selected-hostile-mobs).

### Why don't my rules affect spawn eggs or `/summon`?

The default `position` stage does not cover every way a mob enters the world. Use `"when": "onjoin"` when eggs and commands must also be affected. See [the recipe for disabling mobs](../examples/control-mods-20-recipes.md#disable-one-or-more-mobs), or [the recipe for keeping eggs and commands working](../examples/control-mods-20-recipes.md#disable-natural-hostile-spawning-but-keep-spawn-eggs-and-commands) if that is your goal.

### Why did my `spawn.json` rules stop working after I added `norestrictions`?

On 1.20.1, `norestrictions` in `spawner.json` also bypasses the `position` stage of `spawn.json`. Remove it, or use `"when": "onjoin"` for the related spawn rules. See [how `norestrictions` interacts with spawn rules](./control-mods-20-concepts.md#norestrictions-is-powerful).

### How can I get zombies to spawn more often?

Add a `spawner.json` rule with suitable distance, height, and count limits. Start with the [more zombies recipe](../examples/control-mods-20-recipes.md#make-zombies-spawn-more-often). For a complete setup involving several files, see the [zombie apocalypse scenario](../examples/control-mods-20-examples.md#scenario-zombie-apocalypse-world).

### How can I get zombies to spawn during the day?

Normal zombie spawning is restricted by light, so zombies can already spawn in dark places during the day. To spawn them in daylight, see the [example that bypasses light restrictions](../examples/control-mods-20-examples.md#getting-zombies-to-spawn-more). Spawning in sunlight and surviving it are separate concerns; the [zombie apocalypse scenario](../examples/control-mods-20-examples.md#scenario-zombie-apocalypse-world) also shows how to equip zombies with helmets.

### Why doesn't changing Minecraft's time update my day rules?

In Control has its own day counter. Use `/incontrol days` to inspect or change it; changing vanilla time does not directly set that counter. See [how internal days are counted](./control-mods-20-concepts.md#internal-days-are-not-the-minecraft-day-number).

### Why do my `onjoin` actions repeat after a reload or dimension change?

`onjoin` also runs when saved mobs load or mobs transfer between dimensions. Add `"firstjoin": true` alongside `"when": "onjoin"` to limit the rule to a new mob's first join. See [first-join tracking](#first-joins-firstjoin) and the [recipe for blocking new mobs while keeping existing ones](../examples/control-mods-20-recipes.md#block-new-mobs-while-keeping-existing-ones).

### Why does my `spawner.json` rule spawn nothing?

Check the required `dimension` inside `conditions`, the mob identifier, spawn distances and heights, count limits, and active phases. Follow the [spawner troubleshooting checklist](./control-mods-20-troubleshooting.md#my-spawnerjson-rule-does-nothing) to check these one at a time.

### How do I find out why a rule is not working?

If the file fails to load, follow the [basic troubleshooting checklist](./control-mods-20-troubleshooting.md#the-basic-checklist). If it loads but a mob spawns unexpectedly, run `/incontrol debug` **before** the next spawn. Aim at the new mob and press **I** or run `/incontrol debug mob`. If a rule blocked the spawn, use `/incontrol debug lastfail minecraft:zombie` with the appropriate mob ID. See [Debugging mob spawns](./control-mods-20-debugging.md) for a worked example.

## Version notes

This reference primarily describes the 1.20.1 implementation. The core rule model also applies to newer versions, but integration and Minecraft internals can differ.

The following builds introduce `phase_changed`, `area_entered`, `area_left` and `day_started`, the `message`, `sound` and `particle` actions, and [area previews](#preview-an-area). They also fix [numeric day intervals](#day-intervals), [counter assignments](#changing-a-counter) and distance checks for cylinders and spheres.

| Minecraft | Forge or NeoForge | Fabric |
|---|---|---|
| 1.20.1 | `1.20-9.7.0` (Forge) | — |
| 1.21.1 | `1.21-10.5.0` | `1.21.1-10.5.0-fabric` |
| 26.1.2 | `26.1.2-10.6.0` | `26.1.2-10.6.0-fabric` |
| 26.2 | `26.2-11.2.0` | `26.2-11.2.0-fabric` |
| 26.3 | `26.3-12.2.0` | `26.3-12.2.0-fabric` |
| 26.4 | `26.4-13.1.0` | `26.4-13.1.0-fabric` |

The optional KubeJS integration is available starting with In Control 1.20-9.5.0 and is also supported in 1.21 and newer versions. The `kubejs` condition only works when KubeJS is installed.

For 1.21:

- `biometype` is no longer available; use `biometags`.
- GameStage support may depend on the exact In Control build.
- Minecraft's loot system changed considerably, so verify advanced loot behavior against the installed build.

For users migrating from 1.19 or older:

- `potentialspawn.json` belongs to the old 1.12 system. On modern versions, use `spawner.json`. The two files have different structures.
- Fx Control was merged into In Control.
- `special.json` was merged into `spawn.json`; use `"when": "finalize"`.
- The old `onjoin` field became `"when": "onjoin"`.
- In 1.20.1, `norestrictions` in `spawner.json` also bypasses `"when": "position"` checks. Use `onjoin` if the related `spawn.json` check must still run.

## Commands

| Command | Purpose |
|---|---|
| `/incontrol reload` | Reload all rule files, stop area previews and clear recorded spawn reports while keeping the current debug setting |
| `/incontrol debug` | Toggle server-wide spawn recording and match logging. Turning it off clears the reports |
| `/incontrol debug mob [target]` | Show the recorded `spawn.json` checks for the mob you are looking at within 32 blocks, or for one specified mob |
| `/incontrol debug lastfail <mob> [rule]` | Show the latest spawn denied by `spawn.json` for a mob ID, optionally by a specific rule number |
| `/incontrol showmobs` | Write registered entity identifiers to the log |
| `/incontrol showstats` | Write `spawner.json` spawn counts and `spawn.json` rule statistics to the server log |
| `/incontrol clearstats` | Reset the statistics counters |
| `/incontrol kill` | Kill entities selected by category or identifier |
| `/incontrol list` | List the mobs currently present in the dimension |
| `/incontrol info` | Show light, time, day, and nearby structure information for the current position |
| `/incontrol days [number]` | Show or set In Control's day counter. Setting it directly does not fire [`day_started`](#start-of-a-new-day). |
| `/incontrol phases` | Show active phases |
| `/incontrol setphase <phase>` | Activate a manually controlled phase |
| `/incontrol clearphase <phase>` | Clear a manually controlled phase |
| `/incontrol numbers` | Show stored named numbers |
| `/incontrol setnumber <name> <value>` | Set a named number |
| `/incontrol area` | Show the named area at the current position |
| [`/incontrol viewarea <name> [seconds]`](#preview-an-area) | Outline a named area with particles only you can see. Defaults to 30 seconds. |
| `/incontrol viewarea off` | Stop your current area preview |

Both `debug mob` and `debug lastfail` require permission level 2. Rule numbers start at **1** in each original JSON file, even when a stage, phase or dimension filters out earlier rules. See [how to read a spawn report](./control-mods-20-debugging.md#read-a-report).

## Technical reference

All rule files belong in `config/incontrol`.

### Rule files

The following rule files are currently supported:
* `phases.json`: with this file you can define sets of globally active common conditions (called phases). These phases can then be used in all following rules as a more efficient and clean way to select rules
* `spawn.json`: with this file you can block spawning of certain creatures under certain conditions. In addition, when a spawn is allowed you can also alter some of the properties of the mob like maximum health and others. Note that the rules in this file only alter already existing spawns. You cannot (for example) with this file alone add blazes to spawn in the overworld. For that you need to look at `spawner.json` too
* `summonaid.json`: this is a file that is structured the same as spawn.json but is only used when zombies are summoned for aid
* `spawner.json`: this is a new spawning system (from 1.16.5 onwards) that you can use instead of the currently broken potentialspawn
* `loot.json`: with this file you can control the loot that mobs drop when they are killed based on various criteria
* `experience.json`: this file controls how much experience you get from killing mobs. It has a similar structure to `loot.json` except that you cannot control experience based on the type of damage (like magic, fire, explosion, ...)
* `effects.json`: with this file you can add effects to the player based on various conditions
* `breakevents.json`: with this file you can add effects to the player or world when a block is broken (and also prevent the block from breaking)
* `placeevents.json`: with this file you can add effects to the player or world when a block is placed (and also prevent the block from being placed)
* [`rightclicks.json`](#left-click-and-right-click) runs actions when a player uses a block or interacts with an entity. You can cancel normal use.
* [`leftclicks.json`](#left-click-and-right-click) runs actions when a player starts mining a block or attacks an entity. You can cancel mining or the attack.
* `areas.json`: with this file you can define named areas that can be used by the rules
* [`events.json`](#events) runs actions when a block breaks, a mob dies, a phase changes, a player enters or leaves an area, a day starts or another rule fires a custom event.

### `spawn.json`

With this rule file you can control various aspects of when a mob should spawn (or despawn). Note that
you cannot use this file to add new mobs to the game. For that you need to use `spawner.json` too.

The `when` setting selects one of four stages. It defaults to `position`.

* <Anchor id="ic-position" />`position` checks whether a mob can spawn at a particular location. Some spawn methods bypass this stage.
* <Anchor id="ic-finalize" />`finalize` runs during mob setup, before the mob joins the world. Rules can change stats or equipment and can still cancel the spawn.
* <Anchor id="ic-onjoin" />`onjoin` runs when a mob enters the world. It covers spawn eggs, `/summon`, loading saved mobs and dimension changes. Use [`firstjoin`](#first-joins-firstjoin) for new mobs only, or [`spawntype`](#ic-spawntype) to select a particular source.
* `despawn` runs when a mob might despawn. You can use this stage to prevent despawning. It falls outside the spawn report.

#### First joins: `firstjoin`

In Minecraft 1.20.1 and newer, the optional boolean `firstjoin` condition can be used in `spawn.json` together with `"when": "onjoin"`:

- `"firstjoin": true` matches only a new mob's first join, including mobs created by spawn eggs or commands.
- `"firstjoin": false` matches subsequent joins, such as loading a saved mob from disk or transferring it to another dimension.
- Omitting `firstjoin` keeps the usual behavior: the rule can match every join.

Using `firstjoin` with any other `when` value, or without an explicit `"when": "onjoin"`, is a rule-loading error.

Join tracking is saved with the mob and survives chunk/world reloads and dimension transfers. Existing mobs loaded from disk do not count as new, even if they have never been tracked before. This condition describes the mob's first join, not the first time a particular rule matches: a mob is marked as having joined even when no rule matches. All rules evaluated during the same join see the same first-join status, including rules reached through `"continue": true`.

Use `firstjoin: true` to keep an `onjoin` action from repeating on reloads or dimension transfers. See the [recipe for blocking only new mobs](../examples/control-mods-20-recipes.md#block-new-mobs-while-keeping-existing-ones) for a complete example.

#### Results and rule order

Some additional notes about spawn.json. Each rule has a result which can be `allow`, `default`, `deny`, or `deny_with_actions`.
In case of `deny` the spawn will simply be canceled. The difference between `allow` and `default` is that with `default`
some simple vanilla spawn restrictions (like not spawn inside a block) are still tested. When `when`
is equal to `finalize` then the difference between `default` and `allow` is that `default` will still let
the vanilla finalize operation do its job (for example, skeletons will still get their bow). If you
use `allow` then only your own actions will be executed.

The difference between `deny` and `deny_with_actions` is that with `deny` no actions will be executed.

:::info Rule order within each stage
In Control checks active rules from top to bottom within each stage. The first match ends that stage unless the rule has `"continue": true`. If the spawn goes ahead, the next stage checks its own rules. A denial that blocks the spawn ends the [report](./control-mods-20-debugging.md#read-a-report) at that stage.
:::

:::danger Warning
Some modded mobs don't do the proper events in all cases so it is possible you have
to do use the `onjoin` category to get the desired effect (set `when` to `onjoin`).
:::

## Rule Structure

Every rule has three parts:

* `Conditions`: This represents tests that have to be true before the rule can be considered for execution. All conditions in a rule have to be true before the rule will be executed
* `Actions`: This represents things that will be done when the rule is executed
* `Extra`: Some rules need extra things to work and some conditions/actions have extra modifiers that can alter how they work

Rules are evaluated from top to bottom. In most files the first match stops evaluation. In `spawner.json`, `loot.json` and [`events.json`](#events), all matching rules can run.

### Expressions

In some of the conditions it is possible to use expressions.
An expression is basically a string specifying some test to do on an integer value.

Here are a few examples:
* `>10`: evaluate to true if the number we are testing on is greater than 10
* `!=10`: evaluate to true if it is different from 10
* `4-50`: evaluate to true if the number is between 4 and 50 (inclusive)
* `10`: evaluate to true if the number is equal to 10

The following comparators are supported: `>`, `>=`, `<`, `<=`, `=`, and `!=`.

### Numeric Expressions

A few keywords support numeric expressions. These are special expressions that are used to specify integer ranges. For example the `daycount` and `time` tests can use this. The following numeric expressions are supported:
* `greater` or `gt`: evaluate to true if the number is greater than the specified value
* `greaterOrEqual` or `ge`: evaluate to true if the number is greater than or equal to the specified value
* `smaller` or `lt`: evaluate to true if the number is smaller than the specified value
* `smallerOrEqual` or `le`: evaluate to true if the number is smaller than or equal to the specified value
* `equal` or `eq`: evaluate to true if the number is equal to the specified value
* `notEqual` or `ne`: evaluate to true if the number is not equal to the specified value
* `range`: evaluate to true if the number is in the specified range
* `outsideRange`: evaluate to true if the number is outside the specified range
* `repeat`: evaluate to true if the number is in the specified cycle

To clarify this. Here are a few examples:

#### Day number between day 10 and 20 inclusive (both sides)
```json
"daycount": "range(10,20)"
```
#### Time above 1000
```json
"time": "gt(1000)"
```

#### Match days 3 and 4 of each ten-day cycle
```json
"daycount": "repeat(10,3,4)"
```

### Day intervals

Use a positive integer for a recurring interval and a [numeric expression](#numeric-expressions) for a specific day or range. The counter starts at 0.

| Setting | Matching days |
|---|---|
| `"daycount": 7` | 0, 7, 14, 21 and so on |
| `"daycount": "eq(7)"` | Day 7 only |
| `"mindaycount": 7` and `"maxdaycount": 14` | Days 7 through 13 |

In `phases.json`, put these settings inside `conditions`. In `spawn.json`, put them directly on the rule. On Forge 1.20.1, the same applies to `summonaid.json`. For [`day_started`](#start-of-a-new-day), use `parameters`. A new world has no dawn event on day 0.

:::tip Upgrading an existing pack
Builds before the [versions listed above](#version-notes) could report an unknown expression for an integer `daycount` and ignore that condition. If you relied on that behavior, remove just `daycount` and leave your other conditions in place. Existing expressions such as `"repeat(7,0,0)"` still work. Write an interval as `7` without quotes. The string `"7"` is an invalid expression.
:::

### Item filters

Many conditions are very simple but when testing for items things can be a bit more complicated. That's why there is a specific syntax that can be used when testing on items. In this section we will go over all the possibilities and also present a few examples. In most cases when testing for an item (like test if the player holds a specific item in their hand) you can either use a single item filter or else a list of item filters. Let's talk about the case of an individual item filter. The following possibilities are supported:

* `minecraft:sand` (just normal minecraft sand)
* With NBT (same format as for `/give` command): `minecraft:stained_hardened_clay{display:{Lore:[\"My Clay\"]}}`
* A JSON descriptor which supports the following tags:
  * `item`: an item ID (like `minecraft:sand` or `rftools:powercell`)
  * `empty`: a boolean (true or false) indicating if the item is empty or not. If this is present no other tags will be considered
  * `damage`: an expression (see above) which will be evaluated on the damage from the item
  * `count`: an expression which will be evaluated on the number of items in the stack
  * `tag`: a string indicating a block tag (for example `minecraft:stone`, `forge:bookshelves`, ...)
  * `mod`: a string indicating the modid for the item
  * `energy`: an expression which will be evaluated to the amount of Forge Energy present in the item
  * `nbt`: a JSON array. Every object in this array supports the following tags:
    * `tag`: the name of the NBT tag to test on (don't confuse this with the 'tag' above)
    * `value`: the stringified value of the NBT tag to test on
    * `contains`: use this instead of `value` in case the tag represents a list. The value after contains should be a JSON array which in turn contains nbt matching tags like what we're describing now (see example later to make this more clear)

#### Item Filter Examples

The following examples are all applied on `playerhelditem` but it is of course possible to use them for any kind of condition that supports items.

The simplest case.
A simple stick:

```json
{
  "playerhelditem": "minecraft:stick"
}
```

A list of different items:

```json
{
  "playerhelditem": [ "minecraft:stone_pickaxe", "minecraft:stone_axe", "minecraft:stone_shovel", "minecraft:stone_sword" ]
}
```

The same block with some NBT data:

```json
{
  "playerhelditem": "minecraft:stained_hardened_clay{display:{Lore:[\"My Clay\"]}}"
}
```

The same example specified with JSON:

```json
{
  "playerhelditem": {
    "item": "minecraft:stained_hardened_clay",
    "nbt": [
      {
        "tag": "display",
        "value": "My Clay"
      }
    ]
  }
}
```

An empty hand:

```json
{
  "playerhelditem": { "empty": true }
}
```

In this example we need a damage pickaxe:

```json
{
  "playerhelditem": {
    "item": "minecraft:iron_pickaxe",
    "damage": ">0"
  }
}
```

In this final example we test if a pickaxe has a specific enchantment (unbreaking in this case):

```json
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
  }
}
```

### Block Filters

Similarly to item filters there is also the `block` condition that can test on the existence of a specific block.
Like with items it is possible to specify a list or a single block filter.
Here are the possibilities on an individual block filter:

* `minecraft:sand`: a block matching this id. Metadata and/or properties are ignored
* `tag:forge:barrels/wooden`: a block matching the specified tag
* A JSON descriptor which supports the following tags:
  * `block`: a block ID (like `minecraft:sand` or `rftools:powercell`)
  * `properties`: (only if `block` is used). This is a JSON array with properties to match against. As soon as this is present a blockstate will be constructed made out of the block and the properties specified here and the match has to be exact. So properties that are not specified here will be put to their default value
  * `tag`: a string indicating a tag (for example `forge:barrels/wooden`, `minecraft:planks`, ...)
  * `mod`: a string indicating the modid for the block
  * <Anchor id="ic-energy" />`energy`: an expression which will be evaluated to the amount of Forge Energy present in the block
  * <Anchor id="ic-contains" />`contains`: either a single JSON object or else an array of JSON objects representing item filters as explained in the item filter section. The contains test will succeed if it finds any matching item in the inventory (if the block to test actually represents an inventory)
  * `side`: this is a modifier for both `energy` and `contains`. If present it will indicate the side from which we want to examine the energy or inventory contents. If not present the 'null' side is used. This should be a string like `east`, `west`, `south`, `north`, `up`, or `down`.

From 1.20 and later there is also a new 'blocktest' command that supports the above keywords but in addition also supports these. Preferably use this instead of 'block' as it is more flexible:

* 'distbelow': an integer indicating how far below to check for this block (default 1)
* 'distabove': an integer indicating how far above to check for this block (default 0)
* 'onlyair': a boolean indicating if only air blocks are valid in between (default false)

#### Block Filter Examples

Using 'blocktest' we test if the spawn location is under leaves and if so we don't allow a hostile mob to spawn there:

```json
{
  "blocktest": {
    "tag": "minecraft:leaves",
    "distabove": 8,
    "onlyair": true
  },
  "hostile": true,
  "result": "deny"
}
```

A diamond block:

```json
{
  "block": "minecraft:diamond_block"
}
```

A block of planks:

```json
{
  "block": "tag:minecraft:planks"
}
```

Or in JSON syntax:

```json
{
  "block": { "tag": "minecraft:planks" }
}
```


An RFTools powercell containing more than 1000000 energy:

```json
{
  "block": {
    "block": "rftoolspower:powercell",
    "energy": ">1000000"
  }
}
```

A chest containing more than 10 sticks:

```json
{
  "block": {
    "block": "minecraft:chest",
    "contains": {
      "item": "minecraft:stick",
      "count": ">10"
    }
  }
}
```

A powered button:

```json
{
  "block": {
    "block": "minecraft:stone_button",
    "properties": [
      {
        "name": "powered",
        "value": "true"
      }
    ]
  }
}
```

### Mob Counter

The `maxcount` and `mincount` tags to control mob spawning can be either a simple number or string containing a number and a mob, but it can also be a more complex JSON with various conditions.
The following tags are supported:

* `amount`: the amount to compare with (can be scaled!)
* `perplayer`: if this is true the amount will be scaled with the amount of players present
* `perchunk`: if this is true the amount will be scaled with the amount of loaded chunks divided by 289 (this is how vanilla mobcap works)
* `mod`: if this is set all mobs of a given mod are counted (can be used in combination with hostile, passive, or all)
* `hostile`: if this is set all hostile mobs are counted
* `passive`: if this is set all passive mobs are counted
* `all`: if this is set all mobs are counted
* `mob`: this is a single mob or a list of mobs. If this is present only those mobs are counted

It's important to note that what is being counted depends on what you specify
in the `mincount` or `maxcount` json. If you don't specify`mod`, `hostile`, `passive`,
`all`, or `mob` then it will count the number of mobs of the same type as the mob
that is being spawned. 

However, as soon as you specify any of those keywords it will count what you
specify. For example if you specify a skeleton mob inside the `mincount` block then
it will count skeletons even if the counter is being used in a rule that spawns zombies.

#### Mob Counter Examples

In `spawn.json`: deny skeletons if there are already more then 50 hostile mobs present per player:

```json title="spawn.json"
  {
    "dimension": "minecraft:overworld",
    "mob": "minecraft:skeleton",
    "mincount": {
      "amount": 50,
      "hostile": true,
      "perplayer": true
    },
    "result": "deny"
  }
```

In `spawn.json`: deny all mobs of a given mod if there are already more than 50 mods of that mod present, scaled based on vanilla mob cap rules:

```json title="spawn.json"
  {
    "dimension": "minecraft:overworld",
    "mod": "horriblecreatures",
    "mincount": {
      "amount": 50,
      "mod": "horriblecreatures",
      "perchunk": true
    },
    "result": "deny"
  }
```

Contrast above example with the old syntax where it would compare the amount of each individual mob of the given mod:

```json
  {
    "dimension": "minecraft:overworld",
    "mod": "horriblecreatures",
    "mincount": 50,
    "result": "deny"
  }
```

### Conditions

Use the [condition table](./control-mods-20-table.md) to check which files accept each condition. Within a rule, all conditions must match.

#### Mobs and spawn sources

* <Anchor id="ic-mob" />`mob` selects one entity type ID or a list of IDs. A list matches any of the listed types.
* <Anchor id="ic-hostile" />`hostile` and <Anchor id="ic-passive" />`passive` select mobs by category. For example, `"hostile": true` matches hostile mobs of any type.
* <Anchor id="ic-spawntype" />`spawntype` checks why the mob spawned. Supply one reason or a list. For example, `spawn_egg` matches spawn eggs, `structure` matches structure generation and `conversion` includes curing a zombie villager. In Minecraft 1.20.1, `/summon` uses `command`. The separate `mob_summoned` reason covers mobs summoned by other mobs.
* <Anchor id="ic-spawner" />`spawner` checks whether the source is a mob spawner block.
* <Anchor id="ic-incontrol" />`incontrol` matches attempts from [`spawner.json`](#custom-spawner-system-spawnerjson) when set to `true`. To select mobs created by an [event action](#event-spawn), use `eventspawn`.

#### Location and light

* <Anchor id="ic-dimension" />`dimension` checks the dimension ID, such as `minecraft:overworld`.
* <Anchor id="ic-biome" />`biome` checks the biome at the position. Use a biome ID such as `minecraft:plains` or a list of IDs.
* <Anchor id="ic-structure" />`structure` checks whether the position is inside a named structure. Use `structuretags` to select a group of structures.
* <Anchor id="ic-minheight" />`minheight` and <Anchor id="ic-maxheight" />`maxheight` check the Y coordinate. Both limits include the specified value.
* <Anchor id="ic-seesky" />`seesky` checks whether the position has a view of the sky. A position can pass this check at night.
* `minlight` and <Anchor id="ic-maxlight" />`maxlight` check block light from 0 to 15. Sunlight does not count towards these limits.
* <Anchor id="ic-blockoffset" />`blockoffset` moves the position used by a [block filter](#block-filters). Use `x`, `y` and `z` for relative offsets, or `{"look": true}` to check the block a player is looking at.

#### Other common conditions

* <Anchor id="ic-playerhelditem" />`playerhelditem` checks an [item filter](#item-filters) against the player's main hand. Use `offhanditem` for the off hand. In [click rules](#choose-the-target-and-hand), `helditem` checks the hand used for the click.
* <Anchor id="ic-random" />`random` gives the rule a chance to match on each check. For example, `0.5` means a 50% chance.

#### KubeJS server persistent data

The optional `kubejs` condition tests top-level values stored in KubeJS's `server.persistentData`. KubeJS must be installed to use this condition. Values stored only in KubeJS's `global` object are not examined. The condition accepts either one variable-check object or an array of checks. When it is an array, every check must match:

```json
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
]
```

Every check requires a non-empty string named `variable`, which identifies a top-level key in `server.persistentData`, and exactly one value field:

* `bool`: a boolean value. Boolean checks compare for equality and cannot have a `condition` field.
* `int`: a whole number.
* `double`: any numeric value, including a decimal.

The `int` and `double` forms accept `=`, `==`, `!=`, `<>`, `>`, `>=`, `<`, and `<=` in `condition`. If `condition` is omitted, equality is used.

A missing persistent-data value does not match. A value also does not match when its stored type is incompatible; for example, the string `"5"` is not a number. Numeric values in `server.persistentData` work with both `int` and `double` checks. A `double` comparison keeps the decimal part and does not truncate it to an integer.

The condition is available in `spawn.json`, `summonaid.json`, `loot.json`, `experience.json`, `effects.json`, `breakevents.json`, `placeevents.json`, `leftclicks.json`, and `rightclicks.json`. It is also available in `phases.json`, in the `conditions` object of `events.json`, and inside the `and` and `not` blocks of a `spawner.json` `conditions` object. It is not a top-level `spawner.json` condition. See the [complete KubeJS examples](../examples/control-mods-20-examples.md#kubejs-server-persistent-data-conditions).

### Actions

In this section all the actions per rule type are listed.

The following actions are possible in all rules:

* <Anchor id="ic-setphase" />`setphase`: this is a string representing a phase that will be set
* `clearphase`: this is a string representing a phase that will be cleared
* `togglephase`: this is a string representing a phase that will be toggled
* <Anchor id="ic-changenumber" />`changenumber` updates a [named counter](#changing-a-counter). For example, `"changenumber": "kills=+1"` adds one to `kills`.
* <Anchor id="ic-customevent" />`customevent`: this is a string representing a custom event that will be fired. See the event system section for more information

#### Spawn and SummonAid

For `spawn.json` the following actions are supported:

* `result`: this is either 'deny', 'allow', 'default', or not specified. If you don't specify a result then whatever other mob control mods have decided is preserved. If you specify a result then In Control will take over (since the In Control rule will fire last). Use 'deny' to block the spawn. If 'allow' is used then the spawn will be allowed even if vanilla would normally disallow it (i.e. too much light). If 'default' is used then it is possible the spawn can still be denied if there is not enough light for example. Unless 'deny' is used then you can use any of the following actions:
* <Anchor id="ic-spawn-nbt" />`nbt`: allows you to add NBT to a spawned mob
* `customname`: allows you to set a custom name for the spawned mob
* <Anchor id="ic-healthmultiply" />`healthmultiply`: this is a floating point number representing a multiplier for the maximum health of the mob that is spawned. Using 2 here for example would make the spawned mob twice as strong.
* <Anchor id="ic-healthadd" />`healthadd`: this is a floating point number that is added to the maximum health
* `healthset`: this is a floating point number that is used as the maximum health
* `speedmultiply`: this is a floating point number representing a multiplier for the speed of the mob
* `speedadd`: this is a floating point number that is added to the speed
* `speedset`: this is a floating point number that is used as the speed
* `damagemultiply`: this is a floating point number representing a multiplier for the damage that the mob does
* `damageadd`: this is a floating point number that is added to the damage
* `damageset`: this is a floating point number that is used as the damage
* `armormultiply`: this is a floating point number representing a multiplier for the armor of the mob
* `armoradd`: this is a floating point number that is added to the armor
* `armorset`: this is a floating point number that is used as the armor
* `armortoughnessmultiply`: this is a floating point number representing a multiplier for the armor toughness of the mob
* `armortoughnessadd`: this is a floating point number that is added to the armor toughness
* `armortoughnessset`: this is a floating point number that is used as the armor toughness
* `attackspeedmultiply`: this is a floating point number representing a multiplier for the speed of the mob
* `attackspeedadd`: this is a floating point number that is added to the speed
* `attackspeedset`: this is a floating point number that is used as the speed
* `followrangemultiply`: this is a floating point number representing a multiplier for the follow range of the mob
* `followrangeadd`: this is a floating point number that is added to the follow range
* `followrangeset`: this is a floating point number that is used as the follow range
* `knockbackmultiply`: this is a floating point number representing a multiplier for the knockback resistance of the mob
* `knockbackadd`: this is a floating point number that is added to the knockback resistance
* `knockbackset`: this is a floating point number that is used as the knockback resistance
* `knockbackresistancemultiply`: this is a floating point number representing a multiplier for the knockback resistance of the mob
* `knockbackresistanceadd`: this is a floating point number that is added to the knockback resistance
* `knockbackresistanceset`: this is a floating point number that is used as the knockback resistance
* `angry`: this is a boolean that indicates if the mob will be angry at and/or target the nearest player. For zombie pigman this will make them angry at the player immediatelly. Same for enderman and wolves
* <Anchor id="ic-potion" />`potion`: this is either a single string or a list of strings. Every string represents a potion effect which is indicated like this: `<potion>,<duration>,<amplifier>`. For example "minecraft:invisibility,10,1"
* `potionnoparticles`: same as 'potion' but without particles
* `helditem`: this is either a single string or a list of strings. Every string represents a possible item that the spawned mob will carry in its hand. This works only with mobs that allow this like skeletons and zombies. You can also specify a weight with this by adding `<number>=` in front of the string. Like this: "1=minecraft:diamond_sword", "2=minecraft:iron_sword"
* `armorboots`: this is either a single string or a list of strings representing random armor that the spawned mob will wear
* <Anchor id="ic-armorhelmet" />`armorhelmet`: is either a single string or a list of strings representing random armor that the spawned mob will wear
* `armorlegs`: is either a single string or a list of strings representing random armor that the spawned mob will wear
* `armorchest`: is either a single string or a list of strings representing random armor that the spawned mob will wear
* `ai`: this is a json describing how the ai of the mob should be modified when it spawns. See below for more information on the AI system

In addition, `gamestage`, `playerhelditem`, and related tags (which are tied to a player) are also supported.
In that case the nearest player will be used as the basis for deciding the rule.

#### Loot Control

In contrast with most other rule files every rule is evaluated every time. i.e. a successful loot rule doesn't prevent the other loot rules from firing.
Loot supports the following actions:

* `item`: this is a string or a list of strings representing new loot that will be dropped
* `itemcount`: this is a string representing how many items should drop (optionally depending on looting level). For example: `5/7-10/20-30` will drop `5` items at looting `0`, `7-10` items at looting `1` and `20-30` items at looting `2` or beyond
* `nbt`: this is a JSON specifying the NBT that will be used for the loot items
* `remove`: this is a string or a list of strings representing items to remove from the loot
* `removeall`: if this is present then all items will be removed from the loot (before new items are added by this rule)

#### Experience

This is similar to loot control except that it controls how much experience you get from killing a mob.
All keywords from loot control can be used here except the ones that are about damage type (magic, explosion, ...) as that information is not present in this event.
There are four outputs that work for these rules:

* `result`: set this to 'deny' to not give any experience at all
* `setxp`: set a fixed XP instead of the default one
* `multxp`: multiply the normal XP with this number
* `addxp`: after multiplying the normal XP add this amount to the final XP

#### Effects

With effects, you can specify an additional `timeout` keyword in the rule.
This represents the number of ticks that will be waited before testing the rule again.
Keep in mind that some of these rules can be expensive so using a higher timeout will make the rule fire less frequently.

Then there are a number of actions:

* `explosion`: this is a string as follows: `<strength>,<flaming>,<smoking>`. For example `10,true,true` and it will cause an explosion with the given strength
* `setblock` accepts a block ID such as `"minecraft:glass"` or a block with state properties such as `{"block":"minecraft:chest","properties":[{"name":"facing","value":"west"}]}`.
* <Anchor id="ic-give" />`give`: this is either a single string or a list of strings. Every string represents a possible item that the player will get. You can also specify a weight with this by adding `<number>=` in front of the string. Like this: `1=minecraft:diamond_sword`, `2=minecraft:iron_sword`
* `drop`: this is either a single string or a list of strings. Every string represents a possible item that will be dropped. You can also specify a weight with this by adding `<number>=` in front of the string. Like this: `1=minecraft:diamond_sword`, `2=minecraft:iron_sword`
* `potion`: this is either a single string or a list of strings. Every string represents a potion effect which is indicated like this: `<potion>,<duration>,<amplifier>`. For example `minecraft:invisibility,10,1`
* `potionnoparticles`: same as 'potion' but without particles
* `fire`: this is an integer representing the number of seconds that the player should be put on fire
* `clear`: clear all potion effects
* `message`: give a message to the player
* <Anchor id="ic-damage" />`damage`: this is a string with a damage source name followed by an amount of damage. For example `fall=1.0` which would give `1.0` fall damage. All vanilla damage sources are supported (like 'inFire', 'lightningBolt', 'lava', 'cramming', outOfWorld', 'magic', ...)
* `setstate`: if EnigmaScript is present this can be used to set a state with a string like this `state=value`
* `setpstate`: if EnigmaScript is present this can be used to set a player state with a string like this `state=value`
* `command`: this is a string representing a command that will be executed. The @p will be replaced with the player name. For example `give @p minecraft:diamond_sword`
* `addstage`: this is a string representing a game stage that will be added to the player
* `removestage`: this is a string representing a game stage that will be removed from the player

#### Break and Place

There is no `timeout` keyword here.
In addition to the actions that you can do for effects this also has a `result` output which can be `allow` or `deny`.
Note that (in contrast with `spawn.json`) the other actions are still executed even if the rule says `deny`!

#### Left click and right click

Use `leftclicks.json` for mining and attacks, or `rightclicks.json` for use and interaction. Both files take a JSON array in `config/incontrol/`. **The first matching rule runs.** Put specific rules before broader ones. Click rules have no `timeout`.

Use `block` to select a block or `entity` to select an entity. **Rules without `entity` still apply only to blocks**, even if they omit `block`. Existing block rules keep their main-hand behavior. Clicking air does not trigger either file.

The expanded click rules are available starting with these versions. The last column gives the attribute ID to use when changing maximum health.

| Minecraft | Loader | In Control | Max health attribute |
|---|---|---|---|
| 1.20.1 | Forge | 9.6.0 | `minecraft:generic.max_health` |
| 1.21.1 | NeoForge and Fabric | 10.4.0 | `minecraft:generic.max_health` |
| 26.2 | NeoForge and Fabric | 11.1.0 | `minecraft:max_health` |
| 26.3 | NeoForge and Fabric | 12.1.0 | `minecraft:max_health` |

##### Choose the target and hand

| Condition | Example value | What it checks |
|---|---|---|
| `block` | `"minecraft:dirt"` | The clicked block. Accepts [block filters](#block-filters). |
| `entity` | `"minecraft:iron_golem"` | The clicked entity. Accepts an entity type ID, a tag such as `"#minecraft:skeletons"`, or a list of IDs and tags. Use it in place of `block`. |
| `hand` | `"main"` or `"off"` | Left clicks use the main hand. Right clicks default to the main hand. An off-hand rule can run only if Minecraft tries that hand. |
| `helditem` | `{"empty":true}` | The selected hand must be empty. Use `{"empty":false}` for any item, an [item filter](#item-filters) for a specific material, or omit `helditem` for either an empty or a filled hand. |
| `matchnbt` | `{"Silent":true}` | The listed fields must match the saved NBT of the entity or block entity. |
| `entitydata` | `{"frame":true}` | The clicked entity must have all the listed progress fields and values. |
| `notentitydata` | `{"repaired":true}` | Excludes an entity matching all the listed fields. A missing `repaired` flag passes this check. |

`lackhelditem` also uses the selected hand. `playerhelditem` always tests the player's main hand and `offhanditem` always tests the off hand. For example, `"offhanditem":"minecraft:torch"` can be a condition on a main-hand click. To take a torch from the off hand, combine `"hand":"off"`, `"helditem":"minecraft:torch"` and `"consume":true`.

##### Choose what happens

**`"result":"deny"` runs the actions and cancels normal mining, attacking or use.** Omit `result` or use `"default"` to let Minecraft continue after the actions. `"allow"` also lets entity interactions continue and keeps the existing block-use behavior. Messages and inventory actions affect the clicking player.

| Action | Example value | What it does |
|---|---|---|
| `consume` | `true` or `2` | Takes one item or the specified count from the selected hand, even in creative mode. If the stack is too small, the rule does not match. Defaults to `false`. |
| `setblock` | `"minecraft:air"` | Removes the block. Use another block ID or a [block with state properties](#effects) to replace it. |
| `dropblock` | `true` | Requires `setblock`. When the block type changes, generates the original block's normal loot using its block entity and the held tool. The loot table may yield nothing. Defaults to `false`. |
| `nbt` | `{"Health":100}` | Merges saved fields into a non-player entity or a block entity. With `setblock`, it edits the replacement block entity. |
| `attributes` | `{"minecraft:generic.max_health":40}` | Sets base values on a living entity before applying `nbt`. Registered mod attributes work too. The target must have every listed attribute. See the version table for the correct IDs. |
| `setentitydata` | `{"frame":true}` | Merges progress fields into the clicked entity. They survive saves and are shared by all players interacting with that entity. |

`setblock` and `dropblock` are for blocks only. Use `drop` for explicitly named items. The existing `sethelditem` and `setheldamount` actions operate on the selected hand.

Use `matchnbt` and `nbt` for fields that Minecraft or the target mod saves. Supply a JSON object or a quoted SNBT compound. Numeric types matter when matching, so use `"matchnbt":"{Health:100f}"` for a float. Merging preserves unrelated fields and replaces lists as a whole. On 1.21.1 and the 26.x versions above, you can also edit saved block entity components with `"nbt":{"components":{"minecraft:custom_data":{"serviced":true}}}`.

Use `entitydata`, `notentitydata` and `setentitydata` for your own progress flags. The target mod does not need to know about them. See [click examples for blocks and entities](../examples/control-mods-20-examples.md#left-click-examples) and [a two-step repair](../examples/control-mods-20-examples.md#repair-an-entity-in-two-steps).

## Phase System

A phase gives a name to a set of conditions shared across the save. Several rules can check the same phase without repeating its conditions. In Control normally evaluates automatic phases once every 10 ticks. It also checks them before running [`day_started` rules](#start-of-a-new-day).

You can use these conditions in `phases.json`.

* `time`, `mintime` and `maxtime`
* `daycount`, `mindaycount` and `maxdaycount`
* `weather`
* `winter`, `summer`, `spring`, and `autumn`
* `state`
* `kubejs`: tests one or more top-level values in KubeJS's `server.persistentData`; KubeJS must be installed

You can also set phases from commands and rule files. Give manually controlled phases their own names so the next automatic check in `phases.json` does not overwrite them. Use [`phase_changed`](#phase-changes) to react when either kind of phase starts or ends.

## AI System

Using `spawn.json` it is possible to modify mob AI with the `ai` field. This field needs a JSON object with two possible values:

* 'targets': list of targets
* 'goals': list of goals

Goals and targets have the same structure. It's a json with the following possible attributes:

* 'removeall': if this is present (value doesn't matter) then the targets or goals are first cleared. This will remove all existing targets or goals from a spawned mob
* 'priority': except if 'removeall' is given, this is required and indicates the priority of the goal or target
* 'goal': except if 'removeall' is given, this is required and indicates the name of the goal or target. The following are currently supported:
  * 'look_at_player': attributes: 'lookdistance', 'probability', 'onlyhorizontal'
  * 'hurt_by_target': attributes: none
  * 'nearest_attackable_target': attributes: 'mustsee', 'mustreach', 'randominterval'
  * 'melee_attack': attributes: 'speed', 'followingtarget'
  * 'random_look_around': attributes: none
  * 'avoid_entity_goal': attributes: 'entity', 'maxdistance', 'walkspeedmodifier', 'sprintspeedmodifier', 'onlyWhenTargeting'

## Number System

In Control stores named integer counters in the save. All players share them. Use [`/incontrol numbers`](#commands) to inspect their current values.

### Checking a counter

Use `name` and a [numeric expression](#numeric-expressions) to test a counter in a rule, spawner or event condition. This check passes when `counter` is greater than 10.

```json
{
  "name": "counter",
  "expression": "gt(10)"
}
```

### Changing a counter

In `events.json`, supply the counter name and the operation in a [`number` action](#event-number). In other rule files such as `spawn.json`, put the operation after the equals sign in [`changenumber`](#ic-changenumber).

Starting with the [builds listed in the version notes](#version-notes), use a leading integer to set the counter to that value. Start with an operator to change its current value. For example, `"10"` sets the counter to ten and `"+10"` adds ten.

To set `counter` to ten in `events.json`, use this action.

```json
{
  "number": {"name": "counter", "value": "10"}
}
```

The equivalent in `spawn.json` is `"changenumber": "counter=10"`. Both actions apply operations **from left to right**.

| Operation | Effect | Result if the counter starts at 7 |
|---|---|---|
| `"0"` | Reset to zero | 0 |
| `"10"` | Set to ten | 10 |
| `"+10"` | Add ten | 17 |
| `"60-1"` | Set to 60, then subtract one | 59 |
| `"*2-1"` | Double the current value, then subtract one | 13 |
| `"*0+10"` | Multiply by zero, then add ten | 10 |

:::tip Upgrading existing packs
Earlier builds skip the first digit of an assignment. A single digit is rejected, and `"123"` sets 23. If you relied on that result, change the expression to `"23"` when upgrading. Quoted `"010"` still sets ten. Expressions starting with an operator keep their behavior.

For packs that also run on versions without the fix, use `"*0"` to reset to zero or `"*0+10"` to set ten. This works in both `number` and `changenumber`.
:::

## Areas

Define named regions in `areas.json`. Use `/incontrol area` to check your position. A single definition can control spawns, trigger [entry and exit rules](#entering-and-leaving-areas) and select the audience for [messages, sounds and particles](#audience-and-position).

Every area needs these fields.

| Fields | Meaning |
|---|---|
| `name`, `dimension` | A unique name and a dimension ID such as `minecraft:overworld` |
| `type` | `box`, `sphere` or `cylinder` |
| `x`, `y`, `z` | Center block |
| `dimx`, `dimy`, `dimz` | Distance from the center along each axis. A box with `x` set to 100 and `dimx` set to 2 includes x coordinates 98 through 102. |

Use positive radii on the curved axes of spheres and cylinders. See the [crypt example](../examples/control-mods-20-examples.md#open-a-crypt-on-entry-and-reset-it-on-exit) for a complete area and the rules that use it.

### Preview an area

Run `/incontrol viewarea <name> [seconds]` in the area's dimension to see its boundary. Only you see the particles, even on a vanilla client. You need permission level 2. You can leave spawn debugging off.

To try it with the [crypt example](../examples/control-mods-20-examples.md#open-a-crypt-on-entry-and-reset-it-on-exit), save `areas.json`, run `/incontrol reload` and stand near the crypt in the Overworld.

- `/incontrol viewarea crypt` shows the outline for **30 seconds**.
- `/incontrol viewarea crypt 90` shows it for 90 seconds. Use a positive whole number of seconds.
- `/incontrol viewarea off` stops the preview early. The last particles fade away.

Cyan particles trace the outside edges of the blocks included in the area. At your feet, an extra horizontal outline shows where you'll cross the boundary. Spheres and cylinders can look angular because the outline follows the same block rounding as your rules.

![Cyan particles outlining a box above a grass platform in Minecraft](../../../assets/incontrol/viewarea.png)

**Can't see the outline?** Only lines within 64 blocks of you appear. If you're in the middle of a large area, walk towards a side. Starting another preview replaces the previous one. Reloading the rules, changing dimensions or disconnecting ends the preview.

Press **Tab** to complete a name from `areas.json`. You can shorten `/incontrol` to `/ctrl`. Quote names with spaces, as in `/ctrl viewarea "main hall"`. To preview an area named `off`, use `/ctrl viewarea "off"`.

## Events

Put event rules in a JSON array in `config/incontrol/events.json`. Choose a [trigger](#event-triggers) with `on`, give it any required `parameters`, then put the [actions](#event-actions) alongside `on`. Optional [conditions](#event-conditions) decide whether the rule runs.

For example, this file announces each new day to everyone online.

```json title="events.json"
[
  {
    "on": "day_started",
    "message": {"to": "all", "text": "Good morning! It is day {day}."}
  }
]
```

**All matching rules run in file order.** A later rule can see a phase or number changed by an earlier rule. The [examples library](../examples/control-mods-20-examples.md#event-examples) has complete files and in-game tests.

### Event triggers

| `on` | What starts the event | Actor and origin |
|---|---|---|
| [`block_broken`](#block-broken) | A player breaks a matching block. | Breaking player and broken block |
| [`mob_killed`](#mob-killed) | A matching mob dies. | Killer, if available, and the block where the victim died |
| [`custom`](#custom-event) | Another rule fires a named event. | No actor. Original dimension and block position. |
| [`phase_changed`](#phase-changes) | A named phase starts or ends. | No actor. Overworld spawn. |
| [`area_entered`](#area-entered) | A player enters a named area. | Entering player and first block inside |
| [`area_left`](#area-left) | A player leaves a named area. | Departing player, if still online, and last block inside |
| [`day_started`](#start-of-a-new-day) | In Control advances its day counter at dawn. | No actor. Overworld spawn. |

#### Trigger: `block_broken` {#block-broken}

Set `parameters.block` to a [block filter](#block-filters). For example, `"parameters": {"block": "minecraft:diamond_ore"}` matches a player mining regular diamond ore. Actions can target the miner or use the broken block as their origin.

[Example with a private chime and particles at the ore](../examples/control-mods-20-examples.md#mark-a-broken-block-with-particles)

#### Trigger: `mob_killed` {#mob-killed}

Set `parameters.mob` to the victim's entity ID or a list of IDs. Add `"player": true` inside `parameters` to require a player kill. Omit `player` or set it to `false` to allow any cause of death, including falls and attacks by other mobs.

[Example counting zombies killed by players](../examples/control-mods-20-examples.md#show-a-private-kill-counter)

#### Trigger: `custom` {#custom-event}

Set `parameters.name` to the name used by `customevent` in the originating rule. For example, `"customevent": "chicken_instead"` in `spawn.json` pairs with `"parameters": {"name": "chicken_instead"}` in `events.json`.

In Control queues the event with its original dimension and block position. It has no actor, so choose an explicit [audience](#audience-and-position) for messages.

[Example replacing zombies from a mob spawner](../examples/control-mods-20-examples.md#changing-what-a-spawner-spawns)

#### Trigger: `phase_changed` {#phase-changes}

For `phase_changed`, set `parameters.phase` to the name of a [phase](#phase-system). Inside `parameters`, add `"active": true` for the start or `"active": false` for the end. Omit `active` to match both.

Automatic checks, commands and rule actions can all change a phase. Setting an already active phase or clearing an inactive one does nothing. Loading a save and the first automatic check establish the initial state silently.

In Control delivers changes in order once per save at the start of an Overworld tick, after automatic phase checks. `parameters.active` tests the recorded change. `conditions.phase` checks which phases are active when the rule runs. Requiring the very phase that just ended will usually prevent the end rule from running.

[Example and test commands for starting and ending a siege](../examples/control-mods-20-examples.md#announce-the-start-and-end-of-a-siege)

#### Trigger: `area_entered` {#area-entered}

Set `parameters.area` to the name of an [In Control area](#areas). By default every arrival counts, including a player logging in inside the area. Add `"first": true` inside `parameters` for the first arrival in an empty area, or `"first": false` for arrivals while someone is already inside.

See [how In Control counts crossings](#entering-and-leaving-areas) to match a specific number of occupants.

#### Trigger: `area_left` {#area-left}

Set `parameters.area` to the name of an [In Control area](#areas). By default every departure counts, including a player disconnecting inside the area. Add `"last": true` inside `parameters` for the departure that empties the area, or `"last": false` for departures while someone stays behind.

The origin is the last block the player occupied inside the area. If the player disconnects, actions that need an actor have no target.

#### Entering and leaving areas

Both [`area_entered`](#area-entered) and [`area_left`](#area-left) accept `playersbefore` and `playersafter` inside `parameters`. Each filter matches an exact non-negative player count immediately before or after the crossing. For example, `"playersafter": 2` on entry matches the second arrival.

In Control checks the block at each online player's feet at the end of each server tick. The first check after loading or reloading records occupants silently. Teleports and dimension changes count. A visit entirely between checks is invisible.

Overlapping areas work independently. If players swap places during one tick, arrivals count toward occupancy before departures so the area stays occupied. Exit actions run before entry actions.

[Example with first arrival, individual visits and last departure](../examples/control-mods-20-examples.md#open-a-crypt-on-entry-and-reset-it-on-exit)

#### Trigger: `day_started` {#start-of-a-new-day}

`day_started` fires **once for the whole save** each time In Control observes the Overworld change from night to day. Sleeping through the night and using `/time set day` at night both count. Creating a world, reloading rules, setting the counter with `/incontrol days` or jumping from daytime to daytime does not trigger the event.

Omit `parameters` for every dawn. To choose a schedule, put [`daycount`, `mindaycount` and `maxdaycount`](#day-intervals) in `parameters`. For example, `{"daycount": 7}` matches every seventh dawn and `{"daycount": "eq(7)"}` matches only day 7. The lower bound is inclusive and the upper bound is exclusive.

Automatic phases refresh before these rules run. All rules for the same dawn use the new day number for their schedule, even if a command changes the counter during the event.

[Example with a daily reset and a weekly announcement](../examples/control-mods-20-examples.md#refill-a-daily-bounty-pool)

### Event conditions

All checks inside `conditions` must pass. These filters apply to every event type.

| Key | What it checks |
|---|---|
| `dimension` | The event dimension matches one ID or one of a list of IDs. For day and phase events this is the Overworld. |
| `random` | Chance from 0 to 1. For example, 0.25 gives the rule a 25% chance. |
| `phase` | The named phase is active, or every phase in a list is active. |
| `number` | A named counter passes a [numeric expression](#numeric-expressions), for example `{"name":"kills","expression":"ge(10)"}`. You can supply a list of checks. |
| `kubejs` | One or more checks against [KubeJS server persistent data](#kubejs-server-persistent-data). |

### Event actions

Use each action at most once per rule. The table shows the execution order, regardless of the order of the JSON fields. For example, a message can display the value just updated by `number`.

| Action | What it does |
|---|---|
| [`spawn`](#event-spawn) | Tries to spawn mobs near the event origin. |
| [`phase`](#event-phase) | Activates or clears one or more phases. |
| [`number`](#event-number) | Updates a shared counter. |
| [`message`](#messages) | Sends text to chat or the action bar. |
| [`sound`](#sounds) | Plays a registered sound. |
| [`particle`](#particles) | Shows a particle effect. |
| [`command`](#event-command) | Runs a list of commands at the event origin. |

#### Action: `spawn` {#event-spawn}

Set `mob` to an entity ID or a list of IDs. For example, `"spawn": {"mob": "minecraft:chicken"}` tries to spawn one chicken. With a list, In Control picks one mob type at random for the whole group.

| Option | Meaning | Default |
|---|---|---|
| `mincount`, `maxcount` | Minimum and maximum number of mobs to try to spawn | 1 and 1 |
| `mindistance`, `maxdistance` | Minimum and maximum distance in blocks from the event origin | 0 and 10 |
| `attempts` | Number of positions to try per mob | 10 |
| `norestrictions` | Skip the usual spawn position check. The mob still needs room. | `false` |

Event spawns still go through `spawn.json`, where `eventspawn` identifies them.

[Example spawning chickens when a cow dies](../examples/control-mods-20-examples.md#events-spawn-chickens-when-a-cow-is-killed)

#### Action: `phase` {#event-phase}

Set `names` to a [phase](#phase-system) name or a list of names. The action activates the phases by default. To clear them, set `set` to `false`, as in `"phase": {"names": "crypt_active", "set": false}`. An actual change can trigger [`phase_changed`](#phase-changes).

[Example activating a phase on the first arrival and clearing it on the last departure](../examples/control-mods-20-examples.md#open-a-crypt-on-entry-and-reset-it-on-exit)

#### Action: `number` {#event-number}

Supply a counter `name` and a `value`. For example, `"number": {"name": "kills", "value": "+1"}` adds one to `kills`. See [changing a counter](#changing-a-counter) for direct assignments and version compatibility. A [message](#messages) in the same rule can display the new total with `{number:kills}`.

[Example resetting a bounty pool at dawn](../examples/control-mods-20-examples.md#refill-a-daily-bounty-pool)

#### Audience and position

For `message`, `sound` and `particle`, use the object form with `to` to choose **who** receives the action.

| `to` | Recipients |
|---|---|
| `actor` | The player who caused the event. If the actor is missing or is a mob, this action is skipped. |
| `area:crypt` | All players currently inside the named area `crypt` in its own dimension |
| `dimension` | All players in the event dimension |
| `all` | All online players across dimensions |

A message defaults to `actor`. For events without a player, such as `day_started`, choose an audience explicitly.

Sounds and particles also accept `at` to choose **where** the effect plays. Without `to`, nearby players experience the effect at the event origin. With `to`, each recipient gets the effect at their own position by default.

| `at` | Location |
|---|---|
| `origin` | Center of the event block from the [trigger table](#event-triggers) |
| `actor` | Current position of the causing entity. If absent, the effect is skipped. |
| `recipient` | Each recipient's feet. Requires `to`. |

Normal distance and dimension limits still apply to positional effects. For example, `"to": "actor", "at": "origin"` lets only the killer see particles where the mob died, provided the killer is close enough.

#### Action: `message` {#messages}

Use `"message": "Welcome!"` for private chat. In object form, choose the [audience](#audience-and-position) with `to` and use either `text` for literal text or `translate` for a translation key. Add `"actionbar": true` to display the message above the hotbar. With `translate`, pass an optional `with` array of strings for the translation arguments.

Literal text and translation arguments can include `{actor}` (the actor's name, empty if absent), `{day}` (the current day counter) and `{number:name}` (the current value of a shared number, zero if unset).

[Example with a private kill counter and a translation](../examples/control-mods-20-examples.md#show-a-private-kill-counter)

#### Action: `sound` {#sounds}

Use `"sound": "minecraft:block.bell.use"` for a bell at the event origin. The object form requires `id` and accepts `to` and `at` for [audience and position](#audience-and-position). Optional `volume` and `pitch` default to 1. Volume must be non-negative and pitch must be positive. `source` selects a Minecraft `/playsound` category such as `block` or `player` and defaults to `master`.

[Example with a bell for players in a crypt](../examples/control-mods-20-examples.md#open-a-crypt-on-entry-and-reset-it-on-exit)

#### Action: `particle` {#particles}

Use `"particle": "minecraft:flame"` for a single particle at the event origin. In object form, supply `id` and optionally choose the [audience and position](#audience-and-position) with `to` and `at`. For particles that require extra data, include the particle options in the ID string using the `/particle` syntax for your Minecraft version.

| Option | Meaning | Default |
|---|---|---|
| `count` | Whole number from 1 to 4096 | 1 |
| `offset` | Move the center by `[x, y, z]` blocks | `[0, 0, 0]` |
| `spread` | Non-negative spread for all axes, or three axis values | 0 |
| `speed` | Non-negative particle speed | 0 |

[Example with particles at a broken ore block](../examples/control-mods-20-examples.md#mark-a-broken-block-with-particles)

#### Action: `command` {#event-command}

Supply a list of command strings, even for one command. In Control runs them in list order at the [event origin](#event-triggers). `@s` refers to the actor when present. `@p` selects the nearest player to the origin, who may be someone else.

For example, `"command": ["give @s minecraft:emerald 1"]` rewards the player who broke a block. For a [`mob_killed`](#mob-killed) reward, add `"player": true` inside `parameters` so the killer is a player.

## Custom Spawner System (spawner.json)

Starting with 1.16 In Control supports a new spawning system that replaces the potentialspawn system.
Rules of this type are put in `spawner.json`.
Every rule in this file represents an option for one of more mobs to spawn under certain circumstances.
The spawning system works per dimension and only attempts to spawn mobs every second.

:::danger Warning
Warning! `spawner.json` only supports the keywords mentioned here.
Don't use ANY other keyword here.
Some conditions (like biome) are supported through the new 'and' and 'not' keywords (see below)
:::

Every spawner rule has two parts:

* A part describing what will be spawned and how often the rule will fire
* A part describing conditions for spawning

The following JSON keys are possible in the root of every rule:

* `phase`: a string or list of strings representing all phases that must be active for this rule to work
* `number`: a JSON object or a list of JSON objects containing a 'name' and 'expression' key. This is a numeric expression that will be evaluated and if it is true then the rule will work. See the numeric expression section higher up in this wiki for more information
* `mob`: a single mob or list of mobs (like 'minecraft:zombie'). The entire rule will be evaluated for every mob specified in this list. This is a required setting. A mob can also be specified with a json containing the following keys:
  * 'mob': the name of the mob. If this is 'customnpcs:customnpc' then the mob will be a CustomNPC and the following two keywords are also used:
  * 'cloneTab'
  * 'cloneName'
* `weights`: an optional list of weights which will be used in combination with the mobs specified by 'mob'. By using weights you can give some spawns more importance
* <Anchor id="ic-mobsfrombiome" />`mobsfrombiome`: this is a string that can be equal to 'monster', 'creature', 'ambient', 'water_creature', 'water_ambient', or 'misc'. Use this instead of specifying 'mob' manually. This will let the spawn take a random mob (given weight) that is valid for the current biome
* `addscoreboardtags`: this is string or list of strings that can be used to add scoreboard tags to the spawned entity
* <Anchor id="ic-attempts" />`attempts`: the number of times In Control will attempt to find a good position to spawn the mob. By default, this is 1. Note, for good results you typically want at least 20 for this value
* <Anchor id="ic-persecond" />`persecond`: a floating point number indicating the chance of this rule firing. If this is 0.5 then there is a 50% chance that this rule will spawn a mob (meaning that on average it will fire every 2 seconds). The default is 1, which means the rule fires once per second. The maximum is also 1
* <Anchor id="ic-amount" />`amount`: a JSON object containing a 'minimum', 'maximum' and an optional 'groupdistance'. This is the number of mobs that the spawner will attempt to spawn at once. The default is 1 for both. If 'groupdistance' is set then these mobs will spawn in groups (near each other). Note that 'groupdistance' is only for 1.18 and higher
* `conditions`: a JSON object containing a set of conditions (see below)

The following JSON keys are possible in the conditions block (and ONLY those, for other conditions combine with regular spawn rules):

:::danger Warning
Warning! Don't depend on the defaults here. Specify all important conditions explicitly, especially the required dimension.
Especially 'dimension' since that is mandatory!
:::

* `dimension`: a single dimension or list of dimensions (like 'minecraft:overworld'). This is required. If you don't specify any dimensions then nothing will happen
* `mindaycount` and `maxdaycount`: the minimum/maximum daycount to allow this rule to work
* <Anchor id="ic-mindist" />`mindist` and <Anchor id="ic-maxdist" />`maxdist`: the minimum/maximum distance to the player for controlling the spawn. By default, this is equal to 24/120.
* `minverticaldist` and `maxverticaldist`: the minimum/maximum vertical distance to the player for controlling the spawn.
* `minheight` and `maxheight`: the minimum/maximum height of the spawn. By default, this is 1/256
* <Anchor id="ic-norestrictions" />`norestrictions`: remove the mob specific (usually light related) restrictions on spawning and also prevent 'position' spawn events from firing
* `inliquid`: if true then allow spawning in any liquid (this will ignore the mob specific restrictions it might have on spawning in liquids)
* <Anchor id="ic-inwater" />`inwater`: if true then allow spawning in water (this will ignore the mob specific restrictions it might have on spawning in liquids)
* `inlava`: if true then allow spawning in lava (this will ignore the mob specific restrictions it might have on spawning in liquids)
* `inair`: if true then allow spawning in the air
* <Anchor id="ic-maxthis" />`maxthis`: the maximum amount of mobs of the given type
* `maxtotal`: the maximum amount of mobs total
* `maxpeaceful`: the maximum amount of passive mobs
* <Anchor id="ic-maxhostile" />`maxhostile`: the maximum amount of hostile mobs
* `maxneutral`: the maximum amount of neutral mobs
* `maxlocal`: this will cause counting in the spawn box around the player. This is somewhat more expensive so use with care
* `validspawn`: this will add a stronger check to the possible spawn positions to make sure the block is solid as well as correct light and other mob/block specific conditions.
* `sturdy`: this will add a stronger check to the possible spawn positions to make sure the block is sturdy (not a slab for example)
* <Anchor id="ic-and" />`and`: an additional set of positive conditions that all have to be valid before the spawn can happen. See below for a list of conditions
* <Anchor id="ic-not" />`not`: an additional set of negative conditions. If one of those is true the spawn will not happen. See below for a list of conditions

Using conditions in `and` and `not` is a preferred as opposed to doing this in `spawn.json` because it's more optimized. 
Supported conditions in 'and' and 'not':

* `mintime` and  `maxtime`: time constraints. The time is in ticks (0-24000). The default is 0/24000
* `minlight` and `maxlight`: the minimum/maximum block light level for the spawn. The default is 0/15
* `minlight_sky` and `maxlight_sky`: the minimum/maximum sky level for the spawn. The default is 0/15
* `minlight_full` and `maxlight_full`: the minimum/maximum light level for the spawn (including sky level). The default is 0/15
* `biome`: a single biome or list of biomes (like 'minecraft:plains')
* <Anchor id="ic-biometags" />`biometags`: a single biome tag or list of biome tags (like 'minecraft:is_hill')
* `seesky`: if true then the spawn position must be able to see the sky
* `cave`: if true then the spawn position must be in a cave
* `structure`: a single structure or list of structures (like 'minecraft:stronghold')
* <Anchor id="ic-structuretags" />`structuretags`: a single structure tag or list of structure tags (like 'minecraft:is_village')
* `hasstructure`: if true then the spawn position must be in a structure
* `incity`: if true then the spawn position must be in a city
* `inbuilding`: if true then the spawn position must be in a building
* `inmultibuilding`: if true then the spawn position must be in a multibuilding
* `building`: a single building or list of buildings (like 'lostcities:building1')
* `multibuilding`: a single multibuilding or list of multibuildings (like 'lostcities:multibuilding1')
* `instreet`: if true then the spawn position must be in a street
* `insphere`: if true then the spawn position must be in a sphere
* `gamestage`: a gamestage condition
* `kubejs`: one variable check or a list of checks against KubeJS's `server.persistentData`. KubeJS must be installed
* `summer`: if true then it must be summer
* `winter`: if true then it must be winter
* `spring`: if true then it must be spring
* `autumn`: if true then it must be autumn

## Examples

Start with [Common recipes](../examples/control-mods-20-recipes.md) for short configurations, browse the [Examples library](../examples/control-mods-20-examples.md) by topic, or follow a multi-file walkthrough in [Projects](../examples/control-mods-20-projects.md).
