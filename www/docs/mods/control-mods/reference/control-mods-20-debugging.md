---
sidebar_position: 4
title: Debugging mob spawns
slug: /mods/control-mods/control-mods-20-debugging
---

# Debugging mob spawns

Why did a zombie spawn in a lit cave? Did it walk there from a darker spot? In Minecraft 1.20.1 and newer, In Control can show you the position and the `spawn.json` checks from the moment the mob spawned. You can also inspect attempts that a rule blocked.

For a video walkthrough, watch [Debugging spawn rules](https://youtu.be/7-zXNIeEp0o).

## Record a spawn attempt

1. Save your rules and run `/incontrol reload`.
2. If recording is off, run `/incontrol debug`. Check that the message says debug mode is **enabled**.
3. Reproduce the problem with a **new** spawn attempt. Keep debug mode on while you [inspect a mob](#inspect-a-mob) or [look up a denial](#look-up-a-denial).
4. When you have finished reading the report, run `/incontrol debug` again to stop recording and free the history.

The server records `spawn.json` checks for every mob while debugging is on. The server log shows rule matches. The reports in chat also show why other rules failed. Keep the session short because recording uses memory and can generate a lot of log output.

Both inspection commands require permission level 2. You can use `/ctrl` as a shortcut for `/incontrol`.

:::tip Testing a change
`/incontrol reload` clears the reports but leaves debug mode on if it was already enabled. After editing a rule, reload and reproduce the spawn again. Running `/incontrol debug` a second time would switch recording off. Stopping the server also clears the history.
:::

## Inspect a mob

Aim at a mob within 32 blocks and press **I**. This runs `/incontrol debug mob` immediately, which helps when the mob is moving. The shortcut requires In Control on the client. You can change **Debug mob spawn** under **Controls → Key Binds → In Control**.

You can also type `/incontrol debug mob` while looking at the mob, or supply a selector that picks exactly one mob. For example, this inspects the nearest zombie.

```text
/incontrol debug mob @e[type=minecraft:zombie,sort=nearest,limit=1]
```

The report appears in chat. Scroll up to read longer reports. Inspecting a mob reads the saved results, including the original roll for a failed random check. It cannot reconstruct an attempt from before recording started.

If you see `onjoin (loaded from disk)` or `onjoin (rejoin)`, the mob entered the world again. If the header says `original spawn unknown`, try a new mob.

## Look up a denial

When a rule blocks a spawn, there is no mob to target. Run this command to see the last zombie spawn that `spawn.json` denied.

```text
/incontrol debug lastfail minecraft:zombie
```

If several rules block zombies, add the number of the rule you want to investigate.

```text
/incontrol debug lastfail minecraft:zombie 3
```

This finds the last zombie spawn **blocked by rule #3**, even if another rule has blocked a zombie since then. In Control keeps the latest denial per mob type and denying rule across all dimensions.

A condition that fails simply makes that rule miss. Only a matching `deny` or `deny_with_actions` that blocks the attempt gives you a denial report. Vanilla spawn checks, other mods' cancellations and unsuccessful searches for a position in `spawner.json` do not produce one.

## Read a report

Suppose you want zombies underground only in complete darkness. Your extra spawner tries lit spots too, so you rely on rule #3 in `spawn.json` to block those attempts. You spot a zombie beside a torch and press **I**.

```text
minecraft:zombie 103, -40, 33 spawntype=natural incontrol=true
  position - no event recorded
  finalize - no match
    #1 failed seesky=true
    #2 failed maxlight_full=0 (actual 8)
    #3 failed minlight_sky=1 (actual 0)
  onjoin - no match
    #4 failed seesky=true
```

The header gives the mob ID, coordinates and spawn type from the earliest recorded stage. Here `incontrol=true` identifies an attempt from `spawner.json`, even though the spawn type says `natural`. For a mob spawned by the event system you may see `eventspawn=true`.

- **`position - no event recorded`** means In Control saw no position check for this attempt. For example, on 1.20.1 a spawner with `norestrictions` bypasses this stage.
- **`finalize - no match`** means the stage ran and none of its rules matched. Each `failed` line shows the first condition that failed for that rule and, where available, the value at the time of the check.
- **Rules #1 and #4** required a clear view of the sky. Both failed under the cave roof.
- **Rule #2** measured combined light 8. The zombie really did spawn on a lit block.
- **Rule #3** tested sky light. A torch lights the cave without raising its sky light above 0. That explains why the deny rule missed.

Change `"minlight_sky": 1` to `"minlight_full": 1` in the underground deny rule. Run `/incontrol reload`, let the spawner try again and run `/incontrol debug lastfail minecraft:zombie 3`. A successful fix should give you a report like this.

```text
minecraft:zombie 105, -40, 34 spawntype=natural incontrol=true
  position - no event recorded
  finalize - denied by #3
    #1 failed seesky=true
    #2 failed maxlight_full=0 (actual 7)
    #3 matched DENY (stop)
```

The report ends at `finalize` because the zombie never reached `onjoin`. See [the spawn lifecycle](./control-mods-20-concepts.md#the-spawn-lifecycle) for the usual order of the stages.

## Follow the rule numbers

The report, server log and `lastfail` count from **1** in the original `spawn.json` file. In the first example, the first `onjoin` rule is still **#4**. Only rules that ran appear in the report. An inactive phase or an earlier match can leave gaps.

- `(stop)` ends evaluation for that stage. A matching `DEFAULT` rule can still perform actions.
- `(continue)` means evaluation continued after the match. At `position`, the last matching result decides the outcome. At `finalize` and `onjoin`, the first denial stays in effect.

To compare counts over a test period, run `/incontrol clearstats`, let some mobs spawn, then run `/incontrol showstats`. The server log has separate sections for `spawner.json` and `spawn.json`. Each file starts at **Rule 1**. A spawner rule keeps its file number across dimensions and has one combined count.
