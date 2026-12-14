# Commands and Permissions

This page explains the commands and permissions of Leaves.

## Upstream Commands and Permissions

Leaves inherits commands and permissions from Bukkit, Spigot, and Paper.

- [Bukkit commands and permissions](https://bukkit.fandom.com/wiki/CraftBukkit_Commands)
- [Spigot commands and permissions](https://www.spigotmc.org/wiki/spigot-commands/)
- [Paper commands](https://docs.papermc.io/paper/reference/commands/) and [Paper permissions](https://docs.papermc.io/paper/reference/permissions/)

## The `/leaves` Command

Each `/leaves` subcommand has its own permission node, `bukkit.command.leaves.<subcommand>`. Grant `bukkit.command.leaves` to give a player access to all of them.

### `/leaves config`

**Permission** `bukkit.command.leaves.config`

Run `/leaves config <node>` to see the current value of a setting in `leaves.yml`. To change it, run `/leaves config <node> <value>`.

### `/leaves update`

**Permission** `bukkit.command.leaves.update`

Downloads the latest stable build of Leaves for your Minecraft version. Check the server console for details.

### `/leaves counter`

**Permission** `bukkit.command.leaves.counter`

Use hopper counters to measure how many items of each type a farm or machine produces. Point a hopper's output spout at a wool block. Hoppers facing wool blocks of the same color share a counter.

::: warning
When hopper counters are enabled, any hopper facing a wool block counts and clears its entire contents each time it tries to transfer items. You cannot recover these items.
:::

To use this command, set [`settings.modify.hopper-counter.enable`](https://docs.leavesmc.org/en/leaves/reference/configuration#settings.modify.hopper-counter.enable) to `true` in `leaves.yml`.

Usage:

- `/leaves counter` shows whether hopper counters are enabled.
- `/leaves counter enable` turns on hopper counters.
- `/leaves counter disable` stops counting items. Existing counts are preserved, and the timers keep running.
- `/leaves counter <color>` shows the counts for that color and uses game ticks to calculate elapsed time and average output per hour.
- `/leaves counter <color> realtime` shows the same counts but uses real elapsed time to calculate average output per hour.
- `/leaves counter [color] reset` clears the counts for the specified color and immediately restarts its timer. Omit `color` to reset all counters.

Replace `<color>` with a wool color, such as `red` or `light_blue`.

If your farm or machine produces items faster than a hopper can transfer them, enable [`settings.modify.hopper-counter.unlimited-speed`](https://docs.leavesmc.org/en/leaves/reference/configuration#settings.modify.hopper-counter.unlimited-speed) to remove the speed limit on hopper counters.

### `/leaves reload`

**Permission** `bukkit.command.leaves.reload`

Reloads the Leaves configuration from `leaves.yml`.

### `/leaves report`

**Permission** `bukkit.command.leaves.report`

Run `/leaves report <template>` to get a link to a GitHub issue form with your Leaves version already filled in.

Use `bug-report` to report a bug or `not-vanilla` to report behavior that differs from vanilla Minecraft.

### `/leaves blockupdate`

**Permission** `bukkit.command.leaves.blockupdate`

To use this command, set [`settings.modify.no-block-update-command`](https://docs.leavesmc.org/en/leaves/reference/configuration#settings.modify.no-block-update-command) to `true` in `leaves.yml`.

Use `/leaves blockupdate [enable|disable]` to turn block updates on or off server-wide. Run `/leaves blockupdate` to check whether block updates are enabled.

## The `/bot` Command

Use `/bot` to create and manage fake players. See [Fake Player](https://docs.leavesmc.org/en/leaves/reference/fakeplayer) for subcommands and examples.

## Permissions

| Permission node                      | Allows players to                                                          | Default   |
|:-------------------------------------|:---------------------------------------------------------------------------|:----------|
| `bukkit.command.leaves`              | Use all `/leaves` subcommands                                              | Operators |
| `bukkit.command.leaves.<subcommand>` | Use a specific `/leaves` subcommand                                        | Operators |
| `leaves.command.config.notify`       | Receive notifications when someone changes or reloads the configuration    | Operators |
| `bukkit.command.bot`                 | Use all `/bot` subcommands                                                 | Operators |
| `bukkit.command.bot.<subcommand>`    | Use a specific `/bot` subcommand                                           | Operators |
| `leaves.protocol.rei.cheat`          | Use cheat mode in [REI](https://modrinth.com/mod/rei)                      | Operators |
| `leaves.protocol.litematics`         | Transfer [Litematica](https://modrinth.com/mod/litematica) data via Servux | Operators |
| `servux.provider.hud_data.logger`    | Receive [MiniHUD](https://modrinth.com/mod/minihud) data via Servux        | Operators |
