# Welcome to the TetraForce wiki!

Here is a basic to-do list of things we want to implement for the first demo of the game. The demo will feature one dungeon, a town, and a few tasks that need to be done in the overworld to access the dungeon. No randomizer elements will be implemented yet, but the game will be fully networked. We hope for a first run of the demo to last around 20-40 minutes. More things are tentatively planned past this, but these are the focus for the remainder of November.

# To-Do
**Major**
* One dungeon
* Town
* ~~Inventory~~ aesthetics not final
* ~~Tiled support~~ still needs signal support
* ~~Enemy sync~~
* Main HUD
* ~~Chat~~ aesthetic and controls not final
* Chests
* Rupees/Shops

**Minor**
* Boomerang
* Lantern
* Key doors
* NPCs
* Falling down holes
* On/off blocks
* Torch puzzles
* ~~Room lighting (like link to the past basement)~~

**Enemies (equivalents)**
* [Octorok](https://zelda.gamepedia.com/Octorok#Link.27s_Awakening)
  * Slowly creeps around in random directions - every so often shoots a projectile in a random direction
* [Keese](https://zelda.gamepedia.com/Keese#Link.27s_Awakening)
  * Waits until a player is within striking distance and then flies in a curved arc in the general direction of them
* [Slimes](https://zelda.gamepedia.com/Zol#Characteristics)
  * Slime ball that pops out of the ground when player gets near and then slowly moves closer to the player
  * A variant that splits into two smaller slimes when its health is low
  * A smaller variant that attaches itself to the player hindering movement but not dealing damage
* Chasing enemy
  * When it spots a player it pursues them
* Charging enemy
* [Shocky guys](https://zelda.gamepedia.com/Spark#Characteristics_.26_Weaknesses)
  * Follows edges and is not stopped by running into a player
* Some sort of burny dude
* Mask dude (but boomerang takes it off)
* [Leever](https://zelda.gamepedia.com/Leever#Characteristics) AKA Wormlin
  * Moves invisibly underground toward a player, when it is near the player it emerges from the ground and continues pursuing the player for a short time before dropping back underground
  * While underground and in transition it does not deal damage and cannot take damage

We need documentation on various topics, like
* coding styles and guidelines
* asset directions (palette, style, sizes...)
* use of different masks and layers
Will be moved to subpages once available.

Some [[suggestions|suggestions]] captured from [Discord](https://discord.gg/cxTBVCZ)

Future player's manual and game references
* [[Controls|controls]]
* [[Bestiary|bestiary]]
* [[Items|items]]
* [[Quick start on how to edit the game and contribute with Godot|godotprimer]]