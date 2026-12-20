---
sidebar_position: 5
title: Troubleshooting In Control rules
sidebar_label: Troubleshooting
slug: /mods/control-mods/control-mods-20-troubleshooting
---

# Troubleshooting In Control rules

When a rule does not work, first determine whether the file failed to load or whether it loaded but does not match the event you are testing.

## The basic checklist

1. Confirm the file is in `config/incontrol` and has the exact expected name.
2. Check that the outermost JSON value is a list: `[` at the start and `]` at the end.
3. For `spawn.json`, `spawner.json` and `phases.json`, paste the complete file into the [Control Validator](/control-validator).
4. Run `/incontrol reload` after saving.
5. Read any red In Control message in chat.
6. Check the Minecraft server or client log for the detailed parsing error.
7. Temporarily reduce the file to one small rule and test again.
8. Add conditions back one at a time.

The game and log remain the source of truth for the exact installed mod version.

## My event fired but nobody saw or heard it

1. Check the [trigger and its actor](./control-mods-20.md#event-triggers). A plain `message` goes to the triggering player. For a day, phase or custom event, try `"message": {"to": "all", "text": "The rule ran."}` in a test world.
2. Check [who receives the effect and where it plays](./control-mods-20.md#audience-and-position). With `"at": "origin"`, a player can be too far away or in another dimension. For a personal sound, try `"to": "actor"` and omit `at`.
3. If you use `"to": "area:crypt"`, the audience consists of players currently inside. The last person to leave is already outside. Use `"to": "actor"` for a farewell to that player or `"to": "dimension"` for an announcement.
4. For `block_broken`, check whether a rule in `breakevents.json` already handled the break. A matching rule there can prevent the event from reaching `events.json`.

## My area or phase rule did nothing after reload

The first area check after a reload records who is already inside. Run [`/incontrol viewarea <name>`](./control-mods-20.md#preview-an-area) after reloading, then walk across the cyan outline. Use `/incontrol area` to check your position on each side.

For [`phase_changed`](./control-mods-20.md#phase-changes), inspect `/incontrol phases` and change the phase's state. Setting an active phase again produces no event. To detect the end, put `"active": false` in `parameters` and avoid requiring that phase in `conditions`.

## My click rule does nothing

- Check your installed version against the [click rule version table](./control-mods-20.md#left-click-and-right-click). Both files use `entity` for an entity type and `block` for a block. Omitting both matches blocks only.
- Aim at a target you can click in the world. Ordinary dropped items and clicks in the air do not trigger these rules.
- Check the hand and stack size. A rule with `"consume":2` needs at least two items in the selected hand. If the main hand handles a right click, Minecraft may never try the off hand.
- If an earlier rule matches the same target, move the more specific rule up. If the normal attack or use still happens, set `"result":"deny"`.
- If a repair consumes materials but changes nothing, inspect the target with `/data get entity`. Check the saved field name and numeric type. A `setentitydata` flag only tracks progress. See [the repair example](../examples/control-mods-20-examples.md#repair-an-entity-in-two-steps) for the inspection commands.

## “My `spawn.json` allow rule does nothing”

`spawn.json` does not create spawn attempts. Allowing a zombie in a biome does not make Minecraft try to spawn more zombies there.

- To increase or add spawns, create a `spawner.json` rule.
- Use `spawn.json` to reject attempts or modify mobs that are already spawning.

## “My `spawner.json` rule does nothing”

Check these points:

- `dimension` is present inside `conditions`.
- The mob identifier is valid and includes its namespace.
- `mindist` is lower than `maxdist`.
- `minheight` is lower than `maxheight` and covers the player's area.
- A count limit such as `maxthis` has not already been reached. Use `/incontrol list` to inspect current mobs.
- The chosen mob can normally spawn at the attempted position, or you have deliberately configured the needed restrictions.
- The required phase is actually active. Use `/incontrol phases`.

Use `attempts: 20` while testing so In Control has enough chances to find a position. Do not remove all count limits on a production server.

## “Spawn eggs or `/summon` ignore my rule”

The default `spawn.json` stage is `position`, which is aimed at spawn-position checks. Use `"when": "onjoin"` when the rule must also cover entities entering through spawn eggs or commands.

Be aware that `onjoin` is broad: it can also run when an entity enters a dimension.

## “My `onjoin` actions repeat after reloading or changing dimensions”

Add `"firstjoin": true` to the rule to limit it to a new mob's first join. Keep `"when": "onjoin"` explicitly set; `firstjoin` is invalid with any other stage or with the default `position` stage.

First-join tracking survives chunk/world reloads and dimension transfers. Existing mobs loaded from disk are not considered new. If you want a rule to match only returning mobs, use `"firstjoin": false`; omit the condition to match all joins.

A first join is recorded even if none of your rules match. When testing a `firstjoin: true` rule after `/incontrol reload`, create a new mob rather than reusing one already in the world. See [first-join tracking](./control-mods-20.md#first-joins-firstjoin).

## “`spawn.json` stopped working after I added `norestrictions`”

On 1.20.1, `norestrictions` in `spawner.json` bypasses the `position` stage. Remove `norestrictions`, or use `"when": "onjoin"` for the related `spawn.json` rule.

## “My specific exception never works”

Rules are usually checked from top to bottom, and evaluation stops at the first match. Put the specific exception before the broad rule:

```json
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

## “Changing `/time` does not activate my day rule”

Run `/incontrol days` to inspect the counter. Only an observed night-to-day transition fires `day_started`. Setting the counter directly or changing from daytime to daytime skips the event. See the [day 7 test](../examples/control-mods-20-examples.md#refill-a-daily-bounty-pool) and check whether you want [a recurring interval or a specific day](./control-mods-20.md#day-intervals).

## “The rule loaded, but the result is unexpected”

Run `/incontrol debug` **before** reproducing the spawn. Read the report while recording is still on.

- If the mob appeared, aim at it and press **I** or run `/incontrol debug mob`. Look for the first failed condition under each rule you expected to match.
- If the mob never appeared, try `/incontrol debug lastfail minecraft:zombie` with your mob's ID. Add a rule number to find a particular denial. Only attempts blocked by `spawn.json` appear here.
- If there is no history, check that you tested a new attempt after the last reload. Check [the spawner settings](#my-spawnerjson-rule-does-nothing) if no attempt reached `spawn.json`.

See [Debugging mob spawns](./control-mods-20-debugging.md) for a worked example with light levels. Run `/incontrol debug` again when finished to stop recording and clear the reports.

Also verify the value being tested:

- `minlight` and `maxlight` use block light.
- `minlight_sky` and `maxlight_sky` use sky light.
- `minlight_full` and `maxlight_full` use combined light.
- Height is the spawn position, not necessarily the block the player stands on.
- A phase can remain active together with later phases unless its conditions stop matching.

## Useful diagnostic commands

| Command | Use |
|---|---|
| `/incontrol reload` | Reload saved rule files and report parsing errors |
| `/incontrol debug` | Toggle spawn recording and server log messages |
| `/incontrol debug mob [target]` | Inspect the mob under your crosshair or one specified mob |
| `/incontrol debug lastfail <mob> [rule]` | Inspect the most recent denial for that mob ID, optionally by rule number |
| `/incontrol showstats` | Write counts for both spawn files to the server log |
| `/incontrol clearstats` | Reset the counters for a fresh test |
| `/incontrol showmobs` | Write registered entity identifiers to the log |
| `/incontrol info` | Show light, time, day, and structure information at your position |
| `/incontrol list` | Count mobs currently present in the dimension |
| `/incontrol days` | Inspect or change the internal day counter |
| `/incontrol phases` | Show active phases |
| `/incontrol numbers` | Show stored named numbers |
| `/incontrol area` | Show the named area at the current position |
| [`/incontrol viewarea <name> [seconds]`](./control-mods-20.md#preview-an-area) | Show a private outline of the area for 30 seconds by default |
| `/incontrol viewarea off` | Stop your current area preview |

If the reduced one-rule test works but the full file does not, rule order or an earlier broad match is usually the next thing to inspect. See [How In Control rules work](./control-mods-20-concepts.md).
