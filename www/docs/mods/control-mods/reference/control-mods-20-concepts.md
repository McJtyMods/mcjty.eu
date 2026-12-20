---
sidebar_position: 1
title: How In Control rules work
sidebar_label: How rules work
slug: /mods/control-mods/control-mods-20-concepts
---

# How In Control rules work

Read this after completing the [getting started guide](../control-mods-20-getting-started.md). It explains the few ideas that make larger configurations predictable.

## A rule has conditions and actions

A condition asks a question, such as “is this a zombie?” or “is the position in the Overworld?” An action says what to do when every condition matches.

```json
{
  "mob": "minecraft:zombie",
  "dimension": "minecraft:overworld",
  "result": "deny"
}
```

In ordinary language: “When an Overworld spawn attempt is a zombie, deny it.”

All conditions in the same rule must match. If you want to match one of several mobs or dimensions, many fields accept a list:

```json
{
  "mob": ["minecraft:zombie", "minecraft:skeleton"],
  "result": "deny"
}
```

## Rules are checked from top to bottom

For most rule files, the first matching rule is used and later rules are skipped. Put narrow exceptions before broad rules.

```json title="spawn.json"
[
  {
    "mob": "minecraft:zombie",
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

For a zombie, evaluation looks like this:

```text
Rule 1: Is it a zombie?       yes → preserve the spawn and stop
Rule 2: Is it hostile?        not evaluated
```

For a skeleton:

```text
Rule 1: Is it a zombie?       no  → continue
Rule 2: Is it hostile?        yes → deny and stop
```

If the broad hostile denial came first, the zombie exception would never be reached.

The `continue` field is an advanced exception. When it is `true`, the actions of a matching rule run and evaluation continues. In `spawner.json`, `loot.json` and [`events.json`](./control-mods-20.md#events), all matching rules can contribute.

For example, the first player entering a crypt can trigger **two** rules for the same crossing. A rule with `"first": true` starts the encounter. A second rule with no occupancy filter welcomes every visitor, including the first one. See the [complete crypt example](../examples/control-mods-20-examples.md#open-a-crypt-on-entry-and-reset-it-on-exit).

## `spawn.json` and `spawner.json` solve different problems

`spawn.json` reacts to an attempt. An `allow` rule does not cause Minecraft to make more attempts, so a file containing only an allow rule often changes nothing.

`spawner.json` actively makes extra attempts. A typical “more zombies” configuration therefore begins in `spawner.json`. Use `spawn.json` as well only when the extra attempts need filtering or the spawned mobs need modification.

## The spawn lifecycle

The `when` field selects the moment at which a `spawn.json` rule is evaluated:

```text
position  ─────→  finalize  ─────→  onjoin  ─────→  despawn
Check the         Set up the       Enter the       Check whether
spawn location    mob              world           to remove it later
```

| `when` value | Best used for | Important behavior |
|---|---|---|
| `position` | Ordinary natural-spawn restrictions | Default when `when` is omitted; does not cover every way an entity can enter the world |
| `finalize` | Health, damage, speed, equipment, NBT, and AI changes | Runs during mob setup before the mob joins the world |
| `onjoin` | Strong allow/deny checks, spawn eggs, commands, and difficult modded mobs | Also runs on chunk/world reloads and dimension transfers; use `firstjoin` to distinguish new mobs from returning ones |
| `despawn` | Preventing or allowing despawning | Not a spawn check |

The diagram shows the usual order. Some attempts bypass a stage, and a denial can end the attempt early. In Control checks the rules in file order within each stage. For example, a `finalize` rule can run before an `onjoin` rule that appears above it in the file. The [spawn report](./control-mods-20-debugging.md#read-a-report) shows which stages ran and keeps the original rule numbers.

### Limit `onjoin` rules to new mobs

Add `"firstjoin": true` alongside `"when": "onjoin"` to match only a new mob's first join. This includes spawn eggs and commands, but excludes saved mobs being loaded and mobs transferring between dimensions. The tracking survives chunk/world reloads and dimension transfers, so an action guarded this way will not repeat on those later joins.

Use `"firstjoin": false` to match returning mobs instead. Leave the condition out to keep matching every join. `firstjoin` is only valid with an explicit `"when": "onjoin"`.

This is the first join of the mob, not its first match against a rule. If the other conditions fail on that first join, the mob does not get another first join later. Rules reached through `"continue": true` share the same first-join status for that event. See the [technical reference](./control-mods-20.md#first-joins-firstjoin).

## Results

The table below applies to `spawn.json`. In [click rules](./control-mods-20.md#left-click-and-right-click), `"result":"deny"` runs the rule's actions and cancels the normal interaction. Use it when a repair should consume materials and prevent an attack or normal use.

| Result | Meaning | Do other actions run? |
|---|---|---:|
| `default` | Preserve the normal Minecraft decision and restrictions | Yes |
| `allow` | Explicitly allow, bypassing applicable normal restrictions | Yes |
| `deny` | Cancel the spawn | No |
| `deny_with_actions` | Run actions, then cancel the spawn | Yes |

At `finalize`, `default` lets normal finalization continue—for example, a skeleton can receive its normal bow. An explicit `allow` takes over that decision, so use it only when that is intended.

## `norestrictions` is powerful

In `spawner.json`, `norestrictions` bypasses mob-specific restrictions such as light rules. On 1.20.1 it also bypasses the `position` stage of `spawn.json` for that spawn attempt.

If a `spawner.json` rule uses `norestrictions` and a related `spawn.json` rule appears to do nothing, either:

- remove `norestrictions` and handle the normal restrictions deliberately; or
- evaluate the `spawn.json` rule with `"when": "onjoin"`.

## Chance and attempts are not the same thing

In `spawner.json`:

- `persecond` is the chance, once per second, that the rule starts a spawn operation. `0.5` means a 50% chance each second.
- `attempts` is how many positions In Control may try while looking for a usable spawn location.
- `amount` is how many mobs it tries to place when the operation runs.
- count limits such as `maxthis` prevent unlimited accumulation.

Always give an active spawner rule sensible distance, height, dimension, and count limits. Start conservatively and adjust one value at a time.

## Internal days are not the Minecraft day number

In Control counts night-to-day transitions in the Overworld, including sleep. Use `/incontrol days` to inspect the shared counter. Setting it directly with `/incontrol days 6` leaves [`day_started`](./control-mods-20.md#start-of-a-new-day) silent. The next dawn advances the counter to 7 and fires the event once for the whole save.
