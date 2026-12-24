<div align="center">

<img width="112" src="https://cdn.modrinth.com/data/NnzdhiPb/f3134152c4a3eaab4b0de84fd3d5cbf76031d6c7.png" alt="">

# CommandWhitelist

CommandWhitelist is a plugin that allows you to control<br>precisely what commands players can see and use.

[![Modrinth downloads](https://img.shields.io/modrinth/dt/commandwhitelist?style=flat-square&logo=modrinth&logoColor=white&label=Modrinth%20downloads&color=5a3f63)](https://modrinth.com/plugin/commandwhitelist)
[![GitHub all releases](https://img.shields.io/github/downloads/youhavetrouble/commandwhitelist/total?style=flat-square&label=direct%20release%20downloads&color=5a3f63)](https://github.com/YouHaveTrouble/CommandWhitelist/releases)
[![Spiget Rating](https://img.shields.io/spiget/rating/81326?label=Spigot%20rating&style=flat-square&color=5a3f63)](https://www.spigotmc.org/resources/81326/)
[![CodeFactor Grade](https://img.shields.io/codefactor/grade/github/youhavetrouble/commandwhitelist?style=flat-square)](https://www.codefactor.io/repository/github/youhavetrouble/commandwhitelist)

[![bStats Servers](https://img.shields.io/bstats/servers/8705?label=Bukkit%20servers%20using%20CW&style=flat-square&color=c8793a)](https://bstats.org/plugin/bukkit/CommandWhitelist/8705)
[![bStats Servers](https://img.shields.io/bstats/servers/8704?label=Proxy%20servers%20using%20CW&style=flat-square&color=c8793a)](https://bstats.org/plugin/bungeecord/CommandWhitelist/8704)
[![Discord](https://img.shields.io/discord/821565102108573706?style=flat-square&color=c8793a&label=Discord&logo=discord&logoColor=white)](https://discord.gg/j8KK5dGBps)

**[Download on Modrinth](https://modrinth.com/plugin/commandwhitelist/versions)** | [Wiki](https://github.com/YouHaveTrouble/CommandWhitelist/wiki) | [FAQ](https://github.com/YouHaveTrouble/CommandWhitelist/wiki/FAQ) | [Issues](https://github.com/YouHaveTrouble/CommandWhitelist/issues)

</div>

## Features

- Lock selected commands behind permission
- Block tab completion
- Block command execution
- Block completion and execution of specified subcommands
- Overwrite default "no such command" message with your branding
- Play configurable sounds when a command is denied

## Compatibility

Minecraft 1.13 and newer. The plugin only blocks commands from the server it's on: put it on the proxy for proxy commands, on the backend server for the rest.

| Software | Command |
|---|---|
| Bukkit-based servers (Spigot, Paper, Folia, Pufferfish, Purpur, etc) | `/cw` |
| Waterfall (NOT Bungeecord!) | `/bcw` |
| Velocity | `/vcw` |

## Usage

Commands are sorted into groups. Everyone gets the `default` group, the others need the permission `commandwhitelist.group.<name>`.

```yaml
groups:
  default:
    # WHITELIST: commands players can see and use, with all their subcommands
    commands:
      - help
      - spawn
      - msg
    # BLACKLIST: subcommands that stay blocked
    subcommands:
      - help about
  # needs commandwhitelist.group.builder
  builder:
    commands:
      - warp
    subcommands: []
    custom_command_denied_message: "Builders can't use <command>"
```

| Command | Permission | What it does |
|---|---|---|
| `/cw add <group> <command>` | `commandwhitelist.admin` | Add a command to a group |
| `/cw remove <group> <command>` | `commandwhitelist.admin` | Remove a command from a group |
| `/cw reload` | `commandwhitelist.reload` | Reload the config |
| `/cw help` | | List the commands |

`commandwhitelist.bypass` skips the whitelist completely. Operators have it by default, so test your groups with a normal player.

Having some issues? Make sure to check out the [plugin wiki](https://github.com/YouHaveTrouble/CommandWhitelist/wiki). Found a bug or you think the plugin is missing an important feature? [Create an issue](https://github.com/YouHaveTrouble/CommandWhitelist/issues).
