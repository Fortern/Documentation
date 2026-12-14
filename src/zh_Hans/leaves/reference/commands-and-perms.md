# 命令与权限

本页面解释了 Leaves 的命令与权限。

## 来自上游的命令与权限

作为 Bukkit/Spigot/Paper 的下游，Leaves 继承了它们的命令与权限。

- [Bukkit 命令与权限](https://bukkit.fandom.com/wiki/CraftBukkit_Commands)
- [Spigot 命令与权限](https://www.spigotmc.org/wiki/spigot-commands/)
- [Paper 的命令](https://docs.papermc.io/paper/reference/commands/) 与 [Paper 的权限](https://docs.papermc.io/paper/reference/permissions/)

## leaves 命令

执行 `leaves` 的各个子命令 `<subcommand>`，需要对应的权限节点 `bukkit.command.leaves.<subcommand>`。

### `/leaves config`

权限：bukkit.command.leaves.config

config 子命令由于查看和修改 Leaves 的配置。

用法：

- `/leaves config <node>`
  查看配置节点 `<node>` 的值。
- `/leaves config <node> <value>`
  将配置节点 `<node>` 设置为给定的 `<value>`。

### `/leaves update`

权限：bukkit.command.leaves.update

下载最新稳定版 Leaves。执行后查看控制台获取详情。

### `/leaves counter`

权限：bukkit.command.leaves.counter

漏斗计数器可以按物品种类统计其吸收的物品数量。将漏斗的输出口对准羊毛方块，羊毛的颜色决定使用哪个计数器。指向同色羊毛的漏斗共用一个计数器。

::: warning
启用计数器后，所有指向羊毛的漏斗都会在输出时统计并清空其中的物品。被计数的物品无法取回。
:::

先在 `leaves.yml` 中将 [
`settings.modify.hopper-counter.enable`](https://docs.leavesmc.org/zh_Hans/leaves/reference/configuration#settings.modify.hopper-counter.enable)
设为 `true`，才能使用此命令。

用法：

- `/leaves counter`
  查看漏斗计数器是否已启用。
- `/leaves counter enable`
  启用漏斗计数器。
- `/leaves counter disable`
  停止计数，但不清空数据，也不暂停计时。
- `/leaves counter <color>`
  查看指定颜色的统计结果，按游戏刻计算耗时和产量
- `/leaves counter <color> realtime`
  查看指定颜色的统计结果，按实际耗时计算产量。
- `/leaves counter [color] reset`
  清空指定颜色的计数器，并立即重新计时。若未指定 `color`，则清空所有计数器。

`<color>` 为羊毛颜色的英文名称，如 `red`、`light_blue`。

测试高效率的机器时，可以开启 [
`settings.modify.hopper-counter.unlimited-speed`](https://docs.leavesmc.org/zh_Hans/leaves/reference/configuration#settings.modify.hopper-counter.unlimited-speed)
，避免漏斗的传输速度影响测量结果。

### `/leaves reload`

权限：bukkit.command.leaves.reload

重新加载 Leaves 配置文件 leaves.yml。

### `/leaves report`

权限：bukkit.command.leaves.report

跳转到 Issue 创建页面。会自动填充版本信息。

用法：

- `/leaves report <template>`
  使用模板创建 Issue。模板可选项有 `bug-report` 和 `not-vanilla`。

### `/leaves blockupdate`

权限：bukkit.command.leaves.blockupdate

控制服务器内全局方块更新是否发生。需要开启配置 [settings.modify.no-block-update-command](https://docs.leavesmc.org/zh_Hans/leaves/reference/configuration#settings.modify.no-block-update-command)。

## bot 命令

用于管理假人的命令。参考[假人](https://docs.leavesmc.org/zh_Hans/leaves/reference/fakeplayer)章节。

## Leaves 中的权限

| 权限节点                             | 描述                                                                              | 默认   |
|:-------------------------------------|:----------------------------------------------------------------------------------|:-------|
| `bukkit.command.leaves`              | 执行 leaves 命令的权限                                                            | 管理员 |
| `bukkit.command.leaves.<subcommand>` | 执行 leaves 下某个子命令的权限                                                    | 管理员 |
| `leaves.command.config.notify`       | 用于接收配置修改和重载通知                                                        | 管理员 |
| `bukkit.command.bot`                 | 执行 bot 命令的权限                                                               | 管理员 |
| `bukkit.command.bot.<subcommand>`    | 执行 bot 下某个子命令的权限                                                       | 管理员 |
| `leaves.protocol.rei.cheat`          | 使用 [REI](https://modrinth.com/mod/rei) 模组作弊功能的权限                       | 管理员 |
| `leaves.protocol.litematics`         | 通过 servux 协议传输 [Litematica](https://modrinth.com/mod/litematica) 数据的权限 | 管理员 |
| `servux.provider.hud_data.logger`    | 通过 servux 协议获取 [MiniHUD](https://modrinth.com/mod/minihud) 数据的权限       | 管理员 |
