# Welcome to the PvP-Mode wiki!

This wiki provides info on the features, commands and related aspects of the PvP-Mode mod. It is updated as the mod develops.

# Objectives

* Main objective is to create and manage two distinguishable gameplay modes for players on LOTRmodded minecraft servers: PvP-Mode ON and OFF. This is based on the notion that players usually consciously make a choice for their gameplay to be PvP or non-PvP focussed, and this can change on a regular but not very frequent basis. Dependent on this choice they will plan and undertake quite different activities and the nature of their (roleplay) interaction with other players can differ very significantly. We want to offer players in either of these gameplay modes the best experience.

Other, derived objectives are:

* Manage PvP combat on a server, and many related aspects.

* Provide a better, more predictable, gameplay environment for all players. It must become safer for players who do not wish to engage in PvP combat, and more challenging for players who wish to engage in PvP combat. 

* Strongly reduce the work from server staff involved with meddling disputes about many PvP related issues that occur between players. A side effect is that also the number of rules used to manage PvP should decrease.

# Main features

## Requirements
* Minecraft 1.7.10
* Forge 1.7.10-10.13.4.1614 (-1588 is likely to work as well)
* Java 8

## Implemented
* Enables players to toggle their PvP Mode ON or OFF. The default is OFF.
* Enables operators to override PvP Mode status.
* Enables users to see the PvP Mode of all players in-game via /pvplist.
* Prevents hired NPCs of players with PvP Mode OFF to attack other players and their hired NPCs.
* Prevents hired NPCs of players with PvP Mode ON to attack players with PvP Mode OFF, and their hired NPCs.
* When players with gamemode 1 and/or flight engage in PvP, PvP Mode is automatically switched to OFF. This is shown via /pvplist.
* Player proximity intelligence: Players with PvP Mode ON get info on the approximate distance between them and other players with PvP Mode ON, via /pvplist. The distance shown is rounded up to units of 100 blocks. This simulates the availability of 'little birds' or spies in the field, providing intelligence to the player.
* Customisable settings via a config file for: cooldown and warmup timers and to enable/disable player proximity info and set its accuracy.
* A combat logger, registering when which player or hired unit hit which other player or hired unit with what weapon. The config provides options to select csv or simple log files, and definition of field separators.
* Blocking of use of /pvp and any teleportation within a set time after initiation of PvP combat. This holds for Fast transport by the LOTRmod. Blocking of other means of teleportation depends on a command blacklist which can be defined in the config.
* Item drops upon knockout: Instead of either keepInventory ON or OFF, players lose a configurable number of random parts of their armour and/or of their hotbar slots. The number of each can be defined in the config. Recommended values are 1-2 armour item and 2-4 hotbar items. For this to be effective, gamerule keepInventory must be set to true.
* A LOTRmod compatible 'enemy biome forced PvP Mode ON' feature. Dependent on the biome a player is in, and the players alignment with the faction supposed to control said biome, the mod overrides the PvP Mode of the player and forces it ON. The mod provides a default config file for this feature.

## Planned
This list only shows main features. More detailed additions and improvements can be found in the issues dealt with in the GitHub workspace. With all new features, we strive for optimal configurability by server management.
* _Full compatibility with the SiegeMode mod._
* _A system to limit the use of gear in PvP to specified items dependent on player alignment. Examples: 1) If player has positive alignment with Mordor, use of any elven gear will disable PvP. 2) Only if player has over +500 alignment with Rohan, player can use Marshall armour in PvP. 3) Use of any piece of mithril gear will disable PvP._

# Commands
* /pvp : Toggles the PvP mode of the command user.
* /pvp cancel : Cancels a /pvp toggle provided the warmup time hasn't passed.
* /pvplist : Shows a list of playernames with their current PvP Mode status and the player proximity for players with PvP Mode ON. Text format is in red for players with PvP Mode ON, and green for PvP Mode OFF.
* /pvphelp : Displays commands with brief explanation and values of configuration options.
Only for server operators:
* /pvpadmin [playername] : Toggles the PvP mode of the specified player. 
* /pvpconfig : Displays configuration data.

# Config
Configurable settings (with default values):
* "Cooldown (seconds)"=900
* "Warmup (seconds)"=300
* "Proximity info"=true
* "Distance Rounding Factor"=100
* "PvP event duration since last hit (seconds)"=30
* "Blocking of FT during PvP"=true
* "PvP Mode override check interval (seconds)"=10
* "Enable enemy biome override"= true
* "PvP logging handlers"=csv
* "Command blacklist"=
* "Enable partial inventory loss"= true
* "Items dropped from armour slots"=1
* "Items dropped from hotbar slots"=2

# Permission nodes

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
This document is already outdated as our wishlist has grown rapidly since its last revision. It might be updated with new insights and planned features as the mod develops in some near future.