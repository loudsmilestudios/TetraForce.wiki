# Thoughts and suggestions that came up in chat

## Items
### Rings
Rings were well received on Discord as collectibles, powerups or questitems. Maybe collect rings from each dungeon boss? Maybe each ring will have a different effect, like casting a light all around the player instead of the lamp cone in dark rooms, slow health regen, limited noclip (walk through mobs without touching and taking damage, maybe walk through/over fences), invisibility (makes mobs ignore the player), fear (mobs keep a distance from you) and such. Make them available as an exclusive pick, only one ring active at once (think songs of the flute on the inventory screen). Last boss in a lava arena and the player throws the ring(s) into the lava?

### Bolas
Capture/stun/immobilize mobs with that throwing weapon. Maybe have this as a levelup of the Boomerang?

### Roc's Cape
Upgrade to Roc's feather. Let's the player jump and soar greater distance and higher air control.

## Gameplay
### Player interaction in co-op games
Let players block each other, push on dash into another and get picked up, moved and tossed by other players. Picked up players should be able to free themselves by sword slashing.

### Name tags
How should player names be displayed? Have the player toggle name tags in the game options with additional opacity and delay modifiers? Have a special key/button bind? Show labels once a player enters your camery view? Show tags after viewing a multiplayer overview screen (tab screen in shooters)?

### Ready Room / Lobby
Have all players enter a special scene on game start, where they hang out until the game/race starts with everyone ready to go. That interactive lobby could feature a small tavern, an arena, mini games like a shooting gallery to keep the players entertained while waiting.

### Cave of Ordeals
A chain of generic rooms with waves of enemies of increasing difficulty and restricted health item drops. Might provide items after a certain number of rooms. Keep track of completion times?

### Item swaps and presets
We will use more buttons than the Gameboy provided. That opens up the possibility of having certain items permanently bound to special keys/buttons to avoid item swap fatigue. That means a dedicated action for sword, shield and jump, once the items are picked up.

## Tech stuff
### Export randomizer
Make the game dump the randomized location / item info in some structured way. Simple CSV, JSON or XML. That could enable external tools to display spoilers.

### Live data over websocket
Have the host instance or even each peer stream their current status and inventory over a simple protocol like websocket. That could allow add-ons to be developed to enable spectator views or self updating trackers.