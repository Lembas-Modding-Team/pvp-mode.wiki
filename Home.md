# Welcome to the PvP-Mode wiki!

This wiki provides info on the features, commands and related aspects of the PvP-Mode mod. It is updated as the mod develops.

# Objectives

* Main objective is to create and manage two distinguishable gameplay modes for players on a server: PvP-Mode ON and OFF. This is based on the notion that players usually consciously make a choice for their gameplay to be PvP or non-PvP focussed, and this can change on a regular but not very frequent basis. Dependent on this choice they will plan and undertake quite different activities and the nature of their (roleplay) interaction with other players can differ very significantly. We want to offer players in either of these gameplay modes the best experience.

Other, derived objectives are:

* Manage PvP combat on a server, and many related aspects.

* Provide a better, more predictable, gameplay environment for all players. It must become safer for players who do not wish to engage in PvP combat, and more challenging for players who wish to engage in PvP combat. 

* Strongly reduce the work from server staff involved with meddling disputes about many PvP related issues that occur between players. A side effect is that also the number of rules used to manage PvP should decrease.

# Main features

## Implemented
* Enables players to toggle their PvP Mode ON or OFF. The default is OFF.
* Enables operators to override PvP Mode status.
* Enables users to see the PvP Mode of all players in-game via /pvplist.
* Prevents hired NPCs of players with PvP Mode OFF to attack other players and their hired NPCs.
* Prevents hired NPCs of players with PvP Mode ON to attack players with PvP Mode OFF, and their hired NPCs.
* When players with gamemode 1 and/or flight engage in PvP, PvP Mode is automatically switched to OFF. This is shown via /pvplist.
* A player proximity radar: Players with PvP Mode ON get info on the approximate distance between them and other players with PvP Mode ON, via /pvplist. The distance shown is rounded up to units of 64 blocks (4 chunks).
* Customisable settings via a config file for: cooldown and warmup timers and to enable/disable player proximity radar and set the radar accuracy. Default settings are: 900 and 300 seconds for the timers, enabled radar and 4 chunk accuracy.

## Planned
* _Configurable refresh rate and unit of measure for the distance shown in the player radar function. Units of measure are to be determined._
* _Configurable item drops upon knockout: instead of either keepInventory ON or OFF, players lose a configurable number of random parts of their armour and/or of their active slots. Recommended are 1 armour item and 2-3 active slot items._
* _Configurable registration of 'Who-hit-first' and player log and teleportation events, for server staff to use._
* _Configurable blocking of any teleportation within a set time after initiation of PvP combat._
* _A system to limit the use of gear in PvP to specified items dependent on player alignment. Examples: 1) If player has positive alignment with Mordor, use of any elven gear will disable PvP. 2) Only if player has over +500 alignment with Rohan, player can use Marshall armour in PvP. 3) Use of any piece of mithril gear will disable PvP._

# Commands
* /pvp : Toggles the PvP mode of the command user.
* /pvpcancel : Cancels a /pvp toggle provided the warmup time hasn't passed.
* /pvpadmin [playername] : Toggles the PvP mode of the specified player. Only for server operators.
* /pvplist : Shows a list of playernames with their current PvP Mode status and the player proximity for players with PvP Mode ON. Text format is in red for players with PvP Mode ON, and green for PvP Mode OFF.
* /pvphelp : Displays commands with brief explanation and values of configuration options.

# Config
Configurable settings (with default values):
* "Cooldown (seconds)"=900
* "Distance Rounding Factor"=64
* Radar=true
* "Warmup (seconds)"=300

# Permission nodes

Nodes are accessible by both Essentials plugin and the ForgeEssentials mod.

Operator level permissions:
* pvpmode.command.pvpadmin

Player level permissions:
* pvpmode.pvpcancel
* pvpmode.pvpcommand
* pvpmode.pvphelp
* pvpmode.pvplistcommand

# Additional info

Original idea and description of the mod: [PvP Mode v3 - functional description](https://www.dropbox.com/s/ese010mvy6p9dtv/PvP%20Mode%20-%20version%203.docx?dl=0).
This document will updated with new insights and planned features as the mod develops.