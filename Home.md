# Welcome to the PvP-Mode wiki!

This wiki provides info on the features, commands and related aspects of the PvP-Mode mod. It is updated as the mod develops.

# [Objectives](https://github.com/VulcanForge/pvp-mode/wiki/Objectives)

* Main objective is to create and manage two distinguishable gameplay modes for players on LOTRmodded minecraft servers: PvP-Mode ON and OFF. This is based on the notion that players usually consciously make a choice for their gameplay to be PvP or non-PvP focussed, and this can change on a regular but not very frequent basis. Dependent on this choice they will plan and undertake quite different activities and the nature of their (roleplay) interaction with other players can differ very significantly. We want to offer players in either of these gameplay modes the best experience.

Other, derived objectives are:

* Manage PvP combat on a server, and many related aspects.

* Provide a better, more predictable, gameplay environment for all players. It must become safer for players who do not wish to engage in PvP combat, and more challenging for players who wish to engage in PvP combat. 

* Strongly reduce the work from server staff involved with meddling disputes about many PvP related issues that occur between players. A side effect is that also the number of rules used to manage PvP should decrease.

# [Features](https://github.com/VulcanForge/pvp-mode/wiki/Features)

## Requirements
* Minecraft 1.7.10
* Forge 1.7.10-10.13.4.1614 (-1588 is likely to work as well)
* Java 8

## Compatibility
* LOTRmod Public Beta 33.8: Features taking into account hired NPC's, biomes and alignment and partial inventory drops.
* SiegeMode mod v1.0: Adjustments upon joining sieges.
* SuffixForge v2.1: Partial inventory drop taking into account Soulbound items.
More specific info is provided below.

## Implemented

### Basic Features
* Enables players to toggle their PvP Mode ON or OFF. The default is OFF.
* Enables operators to override PvP Mode status.
* Enables users to see the PvP Mode of all players in-game and their status via /pvplist.
* Enables users and operators to see player PvP Mode status via /pvp(admin) info.
* Prevents hired NPCs of players with PvP Mode OFF to attack other players and their hired NPCs.
* Prevents hired NPCs of players with PvP Mode ON to attack players with PvP Mode OFF, and their hired NPCs.
* When players with gamemode 1 and/or flight engage in PvP, PvP Mode is automatically switched to OFF. This is shown via /pvplist.
* Customisable settings via a config file for the cooldown and warmup timers controlling usage of /pvp. Warmup timers for opting in or out of PvP can be set separately.
* Player proximity and direction intelligence: Players with PvP Mode ON and a spy function (or 'little birds') enabled, get info on the approximate distance between them and other players with PvP Mode ON, via /pvplist. The distance shown is rounded up to units of 100 blocks and the direction is given as one of 8 main wind directions. This simulates the availability of 'little birds' or spies in the field, providing intelligence to the player. Players with PvP Mode ON can have the spy function enabled by default, or they can be empowered to activate or deactivate their 'little birds' themselves. When players are enabled to toggle spies on/off, via '/pvp spy', they will only be able to get proximity and direction info on other players who also have their spies activated.

### PvP Event Control
* A combat logger, registering when which player or hired unit hit which other player or hired unit with what weapon. The config provides options to select csv or simple log files, and definition of field separators.
* Blocking of use of /pvp and any teleportation within a set time after initiation of PvP combat. This holds for Fast transport by the LOTRmod. Blocking of other means of teleportation depends on a command blacklist which can be defined in the config.
* Item drops upon knockout: Instead of either keepInventory ON or OFF, players lose a configurable number of random parts of their armour and/or of their hotbar and/or of their main inventory slots. The number of each can be defined in the config and this can be defined separately for death events caused by PvE or by PvP (including indirect PvP via hired NPCs). Recommended values are 1-2 armour items, 2-4 hotbar items and 3-9 main inventory items. For this to be effective, gamerule keepInventory must be set to true.

### LOTRmod Compatibility
* A LOTRmod compatible 'enemy biome forced PvP Mode ON' feature. Dependent on the biome a player is in, and the players alignment with the faction supposed to control said biome, the mod overrides the PvP Mode of the player and forces it ON. The mod provides two default config files for this feature: one basic one including all biomes that can be considered under 'control' of their home factions, and an extended one that assumes a wider reach of faction spies. The default config file used for this purpose is created in the config folder of a server: 'pvpmode_lotr_enemy_biomes.txt'.
* To help server management manage and communicate on the enemy biomes feature, the mod creates three files in the root folder of the server: 'lotr_mod_biome_ids.txt', 'extended_enemy_biomes.txt' and 'default_enemy_biomes_map.png'.
* Players can optionally drop their skulls when killed with a weapon with "headhunter" even if keepInventory is on.

### SiegeMode mod Compatibility
* The PvP mode is forced to on upon entering sieges.
* The partial inventory loss doesn't apply for players in sieges.
* PvP logging can be disabled for players in a siege.
* Players in a siege don't send or receive proximity and direction information.
* Players in a siege are displayed further down on the PvP list.

### SuffixForge Compatibility
* A configurable option to prevent items marked with 'Soulbound' to be dropped when the partial inventory loss feature is enabled.

### Utilities and Server Management
* Full tab-completion support for all commands.
* Various customisable settings for the abovementioned features in the general config file for the mod: 'pvp-mode.cfg'.
* Global chat messages are now prefixed with a configurable prefix.

## Planned
This list only shows main features. More detailed additions and improvements can be found in the issues dealt with in the GitHub workspace. With all new features, we strive for optimal configurability by server management.
Work has been defined for v2.0.0-BETA, which has no expected release date yet. That version is focuses on a number of long planned improvements, some of which require restructring of the mod. The mod will improve with respect to interfacing and performance as well. Most noteworthy planned changes for now are:

* _Custom PvP override zones/biomes: forcing either PvP Mode ON or OFF. For example to make The Shire biome(s) a permanent PvP free zone or to create temporary war zones around builds where PvP Mode is forced ON._
* _Gear and item allowance for PvP: when PvP Mode ON, specified gear and items cannot be used. For example to make players not use any vanilla potions in PvP, or Mithril armour, or block usage of Orc Draught for players with negative alignment with either of the orcish factions._
* _Priorisation of items types for dropping upon death. This could imply weapons have a higher chance of dropping upon death by PvP combat than any other items in the hotbar or main inventory._
* _Several mechanics preventing abuse / by-passing of PvP Mode OFF for players._
* _Enabling servers to set minimum cooldown time for FT with the LOTRmod, independent of the maximum._

# [Commands](https://github.com/VulcanForge/pvp-mode/wiki/Commands)
* /pvp : Toggles the PvP mode of the command user.
* /pvp cancel : Cancels a /pvp toggle provided the warmup time hasn't passed.
* /pvp info : Displays PvP status information.
* /pvplist all : Shows a list of all names of players in-game with their current PvP Mode status and the player proximity and direction for players with PvP Mode ON and spy function enabled. Text format is in red for players with PvP Mode ON, and green for PvP Mode OFF.
* /pvplist : Shows only players with PvP Mode ON, in order of proximity to command sender.
* /pvplist [count] : Shows the first [count] players of the list.
* /pvphelp : Displays commands with brief explanation and values of configuration options.
* /pvphelp [command] : Displays more detailed information on the specified [command].

Only for server operators:
* /pvpadmin [player] : Toggles the PvP mode of the specified [player].
* /pvpadmin info [player] : Displays PvP status information of specified [player].
* /pvpconfig display : Displays configuration data.

# [Configuration](https://github.com/VulcanForge/pvp-mode/wiki/Configuration)
The config file 'pvp-mode.cfg' holds many configurable options. See the explanation provided with each option in that file to learn more on those options. The list below shows only the main settings.
Configurable settings (with default values):
* "Cooldown (seconds)"=900
* "Warmup on-off (seconds)"=300
* "Warmup off-on (seconds)"=30
* "PvP combat timer (seconds)"=45
* "Proximity info"=true
* "Distance Rounding Factor"=100
* "Show direction"=true
* "PvP event duration since last hit (seconds)"=30
* "Blocking of FT during PvP"=true
* "PvP Mode override check interval (seconds)"=10
* "Enable enemy biome override"= true
* "PvP logging handlers"=csv
* "Command blacklist"=
* "Enable partial inventory loss"= true
* Various settngs to control drops of each of the 3 types of inventory, separately configurable for death events caused by PvE or PvP.
* Various settings to control compatibility with other mods that may be installed on a server.
* Settings to control global chat message format for the mod.

# [Permissions](https://github.com/VulcanForge/pvp-mode/wiki/Permissions)
Nodes are accessible by both the ForgeEssentials mod and the plugins Essentials, PermissionsEx and GroupManager.

Operator level permissions:
* pvpmode.command.pvpcommandadmin
* pvpmode.command.pvpcommandconfig

Player level permissions:
* pvpmode.command.pvpcommand
* pvpmode.command.pvpcommandhelp
* pvpmode.command.pvpcommandlist

# Additional info

See our defined projects and issues in this GitHub portal for more detailed info on next releases, planned features and issues we have ackowledged and wish to deal with.

Original idea and description of the mod: [PvP Mode v3 - functional description](https://www.dropbox.com/s/ese010mvy6p9dtv/PvP%20Mode%20-%20version%203.docx?dl=0).
This document has become outdated as our wishlist has grown rapidly since its last revision. It might be updated with new insights and planned features as the mod develops in some near future.