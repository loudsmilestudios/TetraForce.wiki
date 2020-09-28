# Thoughts and suggestions that came up in chat

## Items

### Rings
Rings were well received on Discord as collectibles, powerups or questitems. Maybe collect rings from optional, randomized shrine like mini-dungeons? Maybe each ring will have a different effect, like casting a light all around the player instead of the lamp cone in dark rooms, slow health regen, limited noclip (walk through mobs without touching and taking damage, maybe walk through/over fences), invisibility (makes mobs ignore the player), fear (mobs keep a distance from you) and such. Make them available as an exclusive pick, only one ring active at once (think songs of the flute on the inventory screen). Last boss in a lava arena and the player throws the ring(s) into the lava?

#### Ring variations
- Ring of summon metal crate. The crate could be used to temporarily block a narrow passage (for both mobs and players!), to bridge a gap in electrical wires or to bridge a narrow chasm without a Roc's feather. The crate will despawn on a timer and has a cooldown.
- Sonar ring, to help traverse dark rooms. Does either a slow moving sweep that faintly lights up along the beam for a short time, or moves like a water ripple, a growing ring that provides a small light source for tiles below the ring. Is it possible to have screen space shaders that use the collision maps of the tiles? Bat ring?
- sound detector ring. When equipped, it shows a sound wave cloud around moving objects in dark rooms. Make impacts of (bomb)arrows visible as well?

### Bolas
Capture/stun/immobilize mobs with that throwing weapon. Maybe have this as a levelup of the Boomerang?

### Roc's Cape
Upgrade to Roc's feather. Let's the player jump and soar greater distance and higher air control.

### Fire fairy
To be kept in a bottle and released in dark rooms. Buzzes off into the direction you are attacking with your A button, providing a small light to scout ahead. Travels in straight lines until a barrier is encountered. Has to be bottled up again before you leave the room or it is gone. Can be bottled by other players? There should be at least one (lava) "pond" of fire fairies that players can go to catch a new one in an empty bottle.

### Lucky Loot
A big, rare, rainbow colored Tetran. Has to be damaged to pop open like a pinata. Can contain a single valuable item (like a high value Tetran or a potion) or explode into a bunch of low value items (small value Tetrans, a bunch of ammo, heart refills). It is a filler item, that is more interesting to receive than just another usual Tetran or an item like the single arrow in ALTTP.

### Fortune Cookies
Might refill the looter's health. The main part of this loot is the message contained within, as this could have several uses:
* general hint about the game
* a solution to a (randomized?) puzzle: "Pull the left lever first, then the right one and the middle one last"
* several cookies throughout the world could be required to assemble a code to a lock for an optional dungeon ("The first number is 3", or "The second symbol is the aardvark")
* in randomized games, they could hint about the vague location of progression items
* just something funny, like a joke or just a message trolling the player ("I've slain countless monsters and all I got was this cookie")

## Gameplay

### Player interaction in co-op games
Let players block each other, push on dash into another and get picked up, moved and tossed by other players. Picked up players should be able to free themselves by sword slashing.

### Puzzles

#### Electric generators and fuel or batteries
They work as locks and keys to power up an electric puzzle. There could be one per room, or one that powers every circuit or power outlet in a dungeon.

#### Torch puzzles that span a whole dungeon
For single player, those candles or torches would be lit forever, but in multiplayer games they would turn off on a timer that depends on the number of players

### Enemies and traps

#### Electric Beamos
A stationary rotating eye with laser beams enemy/trap, that only works when powered up. Might float when powered and collapse to the ground without power? Can be used as a defense that has to be disabled, or to spice up a room when it sits on a wire you need to power up to advance to the next room.

#### Guards and alerters
Soldiers holding a position or patrolling a fixed route, will chase a player that walks into sight and have them re-spawn at the entrance and walk back to its guard position afterwards (if there is a player in the room). Alerters are targets a player can activate with bombs or bomb arrows to lure guards from their posts and sneak through unnoticed.

#### Clockwork beasts
A special enemy, that spawns based on the overall kill counter, say after killing 50 normal enemies. Killing a clockwork beast grants a timed powerup, like slow heart refills, double damage or unlimited ammo for a certain duration. Clockwork beasts are slow moving and don't aggro the player. There should be either a single type of clockwork beasts with a random effect, or differently colored variations of clockwork beasts that grant a distinct effect (green beasts will provide the heart refills, red ones the double damage, blue ones unlimited ammo). Maybe have the clockwork beast cycle through the colors and challenge the player to kill them at the color the player wishes to get the buff from.

### Name tags
How should player names be displayed? Have the player toggle name tags in the game options with additional opacity and delay modifiers? Have a special key/button bind? Show labels once a player enters your camery view? Show tags after viewing a multiplayer overview screen (tab screen in shooters)?

#### Player colors
Have players chose a color along with their character sprite and name. That color is used as a shadow beneath that player on other player's screens. Maybe even marks player positions on a map?

#### Visible Armor type
Have one color (or two, to allow for a shade?) in a player sprite change according to the level of armor the player has equipped as visual feedback

#### Loot pickup and stocks
Have new items cloned to every players inventory on pickup, but each player keeps their own ammo count. Same applies to bottles: once a bottle is picked up, each player gets a copy, but can use and restock it independently.

#### Boss weak spot overlay
Would it be possible to have some kind of "weak spot" overlay for bosses, that players can chose to see as a means of difficulty setting? Skyward Sword had bright colors indicating hit zones on bosses. The overlay could also be triggered by a certain ring or a lens. This would also allow for a "puzzle boss", where you have to have an item equipped to know which part of the boss is vulnerable at any given time. Players could still attempt to brute force the fight, but with the right gear it would be faster and simpler.

### Ready Room / Lobby
Have all players enter a special scene on game start, where they hang out until the game/race starts with everyone ready to go. That interactive lobby could feature a small tavern, an arena, mini games like a shooting gallery to keep the players entertained while waiting.

### Cave of Ordeals
A "cave of ordeals" is a pure combat dungeon, where the player can only advance to a new room, but not back to a previous room. Mobs do not drop items! Provides small prizes like different amounts of coins or pieces of heart after a number of rooms. Could also be made available from the start screen, where players pick their gear and compete for completion time high-scores. Gear selection on the start screen includes number of hearts or armor types, so players could do challenge runs with just three hearts and the likes.

### Item swaps and presets
We will use more buttons than the Gameboy provided. That opens up the possibility of having certain items permanently bound to special keys/buttons to avoid item swap fatigue. That means a dedicated action for sword, shield and jump, once the items are picked up.

### Item interactions
Special effects for certain item combinations, like bow and bombs used at the same time would result in a bomb arrow to be fired, with explosive splash-damage on hit.

## Tech stuff
### Randomizer

#### "Fake items"
Fake items would allow for harder modes or glitches to be taken into consideration at loot distribution. For example, chests in or after a dark room would work on a "darkroomtraversal" condition, where "darkroomtraversal" would be a skill, not an item. It would still be provided to the randomizer as part of the starting equipment, so the randomizer identifies those locations as accessible even if the player does not have a lamp or fire rod. She is simply able to finish dark rooms blindly and can reach those locations. The lamp, fire rod, sonar ring, sound detector ring or fire fairy would trigger this fake item for the randomizer as well. So as soon as one of those real items is picked up, the "darkroomtraversal" trait gets set. Lamps and fire rod would also set another "firesource" fake item, that would make for easier conditions, e.g. on chests after torch puzzles.

#### Randomized "Cave of Ordeals"
Prizes after a certain number of rooms would be fixed, but room layout and mob loadout could be randomized.

#### Swap out rooms
Swap out selected rooms in each dungeon to bring a bit of variety to players doing lots of runs. Replacement rooms do not change the dungeon requirements or overall pathfinding, they are just a variation of the room layout.

### Live data over websocket
Have the host instance or even each peer stream their current status and inventory over a simple protocol like websocket. That could allow add-ons to be developed to enable spectator views or self updating trackers.