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
* Enables users to see the PvP Mode of all players in-game.
* Enables to make hired NPCs of the LOTRmod to not attack players with PvP Mode OFF.
* When players with gamemode 1 and/or flight engage in PvP, PvP Mode is automatically switched to OFF.

## Planned
* _Configurable cooldown and warmup times, incl. in-game chat notifications upon PvP Mode changes. Recommended cooldown/warmup times are 60/20 minutes._
* _Either ensure players who switch from gamemode 0 or acquire flight get PvP Mode OFF, without timer resets, or show their status in the /pvplist, so other players with PvP Mode ON will know._
* _Configurable item drops upon knockout: instead of either keepInventory ON or OFF, players lose a configurable number of random parts of their armour and/or of their active slots. Recommended are 1 armour item and 2-3 active slot items._
* _Enable a blurred player radar for players with PvP Mode ON, providing info on approximate distance between players in the /pvplist. Recommended settings are an accuracy of 8-16 chunks and a refresh rate of once per 10-30 seconds._
* _Configurable registration of 'Who-hit-first' events, for server staff to use._
* _A system to limit the use of gear in PvP to specified items dependent on player alignment. Examples: 1) If player has positive alignment with Mordor, use of any elven gear will disable PvP. 2) Only if player has over +500 alignment with Rohan, player can use Marshall armour in PvP. 3) Use of any piece of mithril gear will disable PvP._

# Commands

* /pvp : Main command, returns '/pvp <on:off> [player]'.
* /pvp on/off : Sets PvP Mode to ON/OFF.
* /pvp on/off playername : Sets PvP Mode of playername to ON/OFF. Only for server operators.
* /pvplist : Shows a list of playernames with their current PvP Mode status. Red coloured names for players with PvP Mode ON, and green for PvP Mode OFF.

# Config

Info to be added.

# Additional info

Original idea and description of the mod: [PvP Mode v2 - functional description](https://www.dropbox.com/s/kazfhqrkvbr5yf3/PvP%20Mode%20-%20version%202.docx?dl=0).
This document will updated with new insights and planned features as the mod develops. It is currently under heavy revision for a v3 release.