---
sidebar_position: 1
title: In Control
---

# In Control documentation

In Control uses rule files to control mob spawning, attributes, loot, experience, player effects, and interactions with blocks and entities.

## Current versions

Watch the [In Control video tutorial on building a zombie apocalypse](https://youtu.be/9Bd2QEjtIok).

Watch the [In Control video tutorial debugging spawn rules](https://youtu.be/7-zXNIeEp0o).

For Minecraft 1.20.1, 1.21, and newer, start with one of these pages:

* [Getting started](./control-mods-20-getting-started.md) — a first working rule, a file chooser, and the JSON basics
* [Common Questions (FAQ)](./control-mods-20.md#common-questions-faq) — short answers to frequent questions, with links to explanations and examples
* [Common recipes](./control-mods-20-recipes.md) — copyable configurations organized by goal
* [Click rules](./control-mods-20.md#left-click-and-right-click) — replace blocks, change entities, or [repair an entity in two steps](./control-mods-20-examples.md#repair-an-entity-in-two-steps)
* [Technical reference](./control-mods-20.md) — every system and advanced setting
* [Debugging mob spawns](./control-mods-20-debugging.md) — inspect a mob in game or find the rule that blocked a spawn
* [Troubleshooting](./control-mods-20-troubleshooting.md) — a diagnostic checklist and common failure modes

The current technical reference is based primarily on the Minecraft 1.20.1 implementation. Version-specific differences are called out where known.

## Older versions

* [Minecraft 1.18 and 1.19](./control-mods-18.md)
* [Minecraft 1.16](./control-mods-16.md)
* [Minecraft 1.12 and older legacy versions](./control-mods-legacy.md)

:::warning Legacy filename
`potentialspawn.json` belongs to the old 1.12 system. On modern versions, use `spawner.json`. The two files have different structures.
:::

## Getting help

Validate modern `spawn.json`, `spawner.json`, and `phases.json` files with the [Control Validator](/control-validator). For community help, see the [McJty Discord invitation video](https://youtu.be/NJoIQ0t64Cc?si=XUs6d2T2qyTQcSBu).
