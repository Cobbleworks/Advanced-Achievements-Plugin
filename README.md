<p align="center">
  <img src="images/plugin-logo.png" alt="Cobbleworks - Advanced Achievements Plugin artwork" width="256" height="256" />
</p>
<h1 align="center">Cobbleworks - Advanced Achievements Plugin</h1>
<p align="center">
  <b>Create configurable milestones for building, exploration, combat, crafting, and more.</b><br>
  <b>Track progress persistently and reward players through items, experience, money, commands, or titles.</b>
</p>
<p align="center">
  <a href="https://github.com/Cobbleworks/Advanced-Achievements-Plugin/releases"><img src="https://img.shields.io/github/v/release/Cobbleworks/Advanced-Achievements-Plugin?include_prereleases&style=flat-square&color=4CAF50" alt="Latest Release"></a>&nbsp;&nbsp;<a href="https://github.com/Cobbleworks/Advanced-Achievements-Plugin/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License"></a>&nbsp;&nbsp;<img src="https://img.shields.io/badge/Java-17+-orange?style=flat-square" alt="Java Version">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Minecraft-1.20+-green?style=flat-square" alt="Minecraft Version">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Platform-Spigot%2FPaper-yellow?style=flat-square" alt="Platform">
</p>

Advanced Achievements provides 30 starter achievements and a configurable framework for adding more. It tracks 19 kinds of player activity, stores progress in SQLite or MySQL, presents achievements in chat and an inventory GUI, and lets players claim item, experience, economy, command, or title rewards.

## Core Features

- 30 editable achievement definitions included with the plugin
- 19 task types covering building, collection, combat, movement, crafting, and play time
- Hidden achievements and prerequisite chains
- Paginated chat and inventory views with click-to-claim rewards
- SQLite by default, with an optional MySQL backend
- Configurable titles, chat messages, sounds, fireworks, and progress displays
- Guided in-game achievement creation and administrative editing
- Public Java API and cancellable progress/unlock events

## Supported Platforms

- Minecraft 1.20 or newer
- Spigot, Paper, Purpur, or a compatible Bukkit server
- Java 17 or newer
- Vault and an economy provider are optional

## Table of Contents

1. [Core Features](#core-features)
2. [Supported Platforms](#supported-platforms)
3. [Installation](#installation)
4. [Third-Party Plugins](#third-party-plugins)
5. [Configuration](#configuration)
6. [Achievement Definitions](#achievement-definitions)
   - [Task Types](#task-types)
   - [Reward Formats](#reward-formats)
7. [Commands](#commands)
8. [Permissions](#permissions)
9. [Data and Operations](#data-and-operations)
10. [Developer API](#developer-api)
11. [Building From Source](#building-from-source)
12. [License](#license)
13. [Screenshots](#screenshots)

## Installation

1. Download the latest jar from [Releases](https://github.com/Cobbleworks/Advanced-Achievements-Plugin/releases).
2. If achievements should award money, install [Vault](https://www.spigotmc.org/resources/vault.34315/) and a Vault-compatible economy plugin.
3. Stop the server and copy the jar into `plugins/`.
4. Start the server to generate `config.yml`, `achievements.yml`, and `messages.yml`.
5. Run `/ach` to view the starter achievements and `/ach gui` to test the inventory view.

## Third-Party Plugins

| Plugin | Required | Purpose |
|--------|----------|---------|
| [Vault](https://github.com/MilkBowl/Vault) | No | Connects `MONEY` rewards to the server's installed economy provider. |

All other task and reward types work without Vault.

## Configuration

The plugin creates three files under `plugins/AdvancedAchievements/`:

| File | Purpose |
|------|---------|
| `config.yml` | Database connection, notifications, progress display, and GUI layout |
| `achievements.yml` | Achievement goals, requirements, rewards, visibility, and prerequisites |
| `messages.yml` | Player-facing messages and GUI labels |

Important `config.yml` groups:

| Group | Main Options |
|-------|--------------|
| `database` | `SQLite` or `MySQL`, SQLite filename, or MySQL connection values |
| `progress-bar` | Enable state, `ACTIONBAR`/`BOSSBAR`, color, style, and update interval |
| `notifications` | Unlock sound, title timings, chat/broadcast behavior, and fireworks |
| `gui` | Row count, items per page, auto-refresh, and refresh interval |
| `defaults` | Default material used when an achievement has no valid icon |

Use `/ach reload` after changing YAML. Keep a backup before changing achievement IDs because player progress is stored against those IDs.

## Achievement Definitions

Achievements are stored below the `achievements:` key:

```yaml
achievements:
  first_steps:
    title: "First Steps"
    description: "Break your first 10 blocks"
    icon: COBBLESTONE
    task:
      type: block_break
      target: ANY
      amount: 10
    rewards:
      - "ITEM:BREAD:5"
      - "XP:100"
    hidden: false
    prerequisites: []
```

### Task Types

| Type | Tracks | Typical Targets |
|------|--------|-----------------|
| `block_break`, `block_place` | Blocks broken or placed | `ANY` or a material |
| `item_pickup`, `item_craft`, `item_smelt` | Collected, crafted, or smelted items | `ANY`, a material, or `LOG` for pickup |
| `mob_kill`, `player_kill` | Entity and player kills | `ANY`, `HOSTILE`, an entity type, or player name |
| `fishing`, `eating`, `enchanting`, `trading` | Common player interactions | `ANY` or the supported item target |
| `mining` | Ore blocks mined | `ANY` or an `_ORE` material |
| `damage_dealt`, `damage_taken` | Damage amounts | Entity type or Bukkit damage cause |
| `walk_distance`, `play_time` | Distance and online time | `ANY` or a world name |
| `breeding`, `taming` | Animal interactions | `ANY` or an entity type |
| `death` | Player deaths | `ANY` or a player name |

Distance is accumulated in centi-blocks and play time in seconds. A prerequisite must be unlocked before progress is accepted for the dependent achievement.

### Reward Formats

| Format | Result |
|--------|--------|
| `ITEM:<material>:<amount>` | Gives items; excess items drop at the player's location when the inventory is full. |
| `XP:<amount>` or `EXPERIENCE:<amount>` | Gives experience points. |
| `MONEY:<amount>` | Deposits money through Vault. |
| `COMMAND:<command>` | Runs a console command with `{player}` and `{uuid}` placeholders. |
| `TITLE:<text>` | Sends the configured title-style reward message. |
| `<material>:<amount>` | Shorthand item reward. |

Rewards are delivered when the player clicks an unlocked, unclaimed achievement in the GUI.

## Commands

`/achievementadmin` is the registered command; `/achadmin` and `/ach` are aliases. Commands are player-only in the current implementation.

| Command | Description |
|---------|-------------|
| `/ach [list] [page]` | Show five visible achievements per page. `<` and `>` navigate relative pages. |
| `/ach info <id>` | Show an achievement's goal, rewards, and prerequisites. |
| `/ach progress <id>` | Show current and required progress. |
| `/ach stats` | Show the player's overall completion percentage. |
| `/ach gui` | Open the inventory-based achievement browser. |
| `/ach create` | Start the guided achievement creation flow. |
| `/ach edit <id> <property> <value>` | Edit `title`, `description`, `icon`, `target`, `amount`, `rewards`, or `hidden`. |
| `/ach delete <id>` | Delete an achievement. |
| `/ach give <player> <id>` | Unlock an achievement for an online player. |
| `/ach reset <player> <id>` | Reset one achievement for an online player. |
| `/ach reload` | Reload configuration, messages, and achievements. |
| `/ach help` | Show commands available to the player. |

The create, edit, delete, give, reset, and reload commands require `advancedachievements.admin`.

## Permissions

| Permission | Default | Purpose |
|------------|---------|---------|
| `advancedachievements.use` | Everyone | Declared for basic achievement access. |
| `advancedachievements.gui` | Everyone | Declared for GUI access. |
| `advancedachievements.claim` | Everyone | Declared for claiming rewards. |
| `advancedachievements.admin` | Operators | Checked by all administrative subcommands. |
| `advancedachievements.create` | Operators | Granular node declared for creation. |
| `advancedachievements.edit` | Operators | Granular node declared for editing. |
| `advancedachievements.delete` | Operators | Granular node declared for deletion. |
| `advancedachievements.give` | Operators | Granular node declared for manual unlocks. |
| `advancedachievements.reset` | Operators | Granular node declared for resets. |
| `advancedachievements.resetall` | Operators | Reserved granular node. |
| `advancedachievements.setprogress` | Operators | Reserved granular node. |

Administrative command checks currently use the parent `advancedachievements.admin` node.

## Data and Operations

- SQLite is the simplest choice for one server and stores data in `achievements.db` by default.
- MySQL settings are read from `database.mysql` and are appropriate when the database must live outside the server folder.
- Player progress is loaded on join, saved on quit, and flushed during plugin shutdown.
- Hidden achievements remain absent from normal listings until unlocked.
- Changing notification or GUI options does not change saved player progress.

## Developer API

Retrieve the API from the running plugin:

```java
AdvancedAchievements plugin = (AdvancedAchievements) Bukkit.getPluginManager()
    .getPlugin("AdvancedAchievements");
AchievementAPI api = plugin.getAchievementAPI();

boolean unlocked = api.hasUnlockedAchievement(player, "first_steps");
api.addProgress(player, TaskType.BLOCK_BREAK, "STONE", 1);
api.giveAchievement(player, "first_steps");
double progress = api.getProgressPercentage(player, "first_steps");
```

The API also supports creating and deleting achievements, custom task registration, reward claims, progress resets, and aggregate counts. Integrations can listen for the cancellable `AchievementProgressEvent` and `AchievementUnlockEvent`.

## Building From Source

Requirements: Java 17 or newer and Maven 3.6 or newer.

```bash
git clone https://github.com/Cobbleworks/Advanced-Achievements-Plugin.git
cd Advanced-Achievements-Plugin
mvn clean package
```

The compiled jar is written to `target/`.

## License

This project is licensed under the [MIT License](LICENSE).

## Screenshots

<table>
  <tr>
    <th>Achievement List</th>
    <th>Reward GUI</th>
  </tr>
  <tr>
    <td><a href="images/screenshot-achievement-list.png"><img src="images/screenshot-achievement-list.png" alt="Achievement list" width="450"></a></td>
    <td><a href="images/screenshot-reward-gui.png"><img src="images/screenshot-reward-gui.png" alt="Reward GUI" width="450"></a></td>
  </tr>
  <tr>
    <th>Unlock Popup</th>
    <th>Progress Command</th>
  </tr>
  <tr>
    <td><a href="images/screenshot-unlock-popup.png"><img src="images/screenshot-unlock-popup.png" alt="Achievement unlock popup" width="450"></a></td>
    <td><a href="images/screenshot-progress-command.png"><img src="images/screenshot-progress-command.png" alt="Progress command output" width="450"></a></td>
  </tr>
  <tr>
    <th>Delete Command</th>
    <th>Achievement Progress</th>
  </tr>
  <tr>
    <td><a href="images/screenshot-delete-command.png"><img src="images/screenshot-delete-command.png" alt="Delete command output" width="450"></a></td>
    <td><a href="images/screenshot-achievement-progress.png"><img src="images/screenshot-achievement-progress.png" alt="Achievement progress display" width="450"></a></td>
  </tr>
</table>
