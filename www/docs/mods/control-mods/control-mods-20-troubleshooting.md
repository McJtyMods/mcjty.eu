---
sidebar_position: 7
title: Troubleshooting In Control rules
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

## My click rule does nothing

- Check your installed version against the [click rule version table](./control-mods-20.md#left-click-and-right-click). Both files use `entity` for an entity type and `block` for a block. Omitting both matches blocks only.
- Aim at a target you can click in the world. Ordinary dropped items and clicks in the air do not trigger these rules.
- Check the hand and stack size. A rule with `"consume":2` needs at least two items in the selected hand. If the main hand handles a right click, Minecraft may never try the off hand.
- If an earlier rule matches the same target, move the more specific rule up. If the normal attack or use still happens, set `"result":"deny"`.
- If a repair consumes materials but changes nothing, inspect the target with `/data get entity`. Check the saved field name and numeric type. A `setentitydata` flag only tracks progress. See [the repair example](./control-mods-20-examples.md#repair-an-entity-in-two-steps) for the inspection commands.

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

In Control maintains its own day counter. Run `/incontrol days` to inspect or set it. The counter advances on night-to-day transitions rather than simply mirroring the vanilla world time.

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

If the reduced one-rule test works but the full file does not, rule order or an earlier broad match is usually the next thing to inspect. See [How In Control rules work](./control-mods-20-concepts.md).
