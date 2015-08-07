### Gameplay:

1. Game time is realtime. Player can set preferred timezone & day-night schedule in preferences. 
Goal: survive waves of zombie attacks each night, using either a defense score system OR tower defense lanes. 
2. The player spawns into the Town, which is a set of upgradeable hexes. When zombies attack, the logarithmically increasing attack score will be compared to the Town’s defense score. 
3. The player may spend Action Points to improve the Town’s defenses (reinforcing walls, building traps, etc), building new structures, tending agriculture. 
4. Leaving Town will fill an Action Points bar per step (up to a maximum - 9,000 - 10,000 steps). Action Points can only be gained by wandering through the World, outside of the Town.
5. The player’s position relative to the town is calculated in steps as well. Hexagonal movement tracks the player’s distance traveled on a procedurally-generated game board.
6. Geohashing: the player will receive notifications and updates while out in the World, which point them towards caches of supplies. Some locations will be seeded by sponsoring vendors, other will be generated randomly from nearby entries in Google Places (https://developers.google.com/places/webservice/)
7. Combat: while out in the World, the player will encounter packs of zombies too. Weapons, armor, turn-based combat.
8. The Town initially begins with a stockpile of resources which dwindle without cooperative replenishing. Food will increase the rate Action Points are earned, or increase the per-day Action Point cap temporarily.
9. Geocaches of supplies or missions can be found at sponsored locations, at specific times (vendors may coordinate special offers or events). Being in the location automatically collects the cache, unless there is a mission objective to be completed (requires vendor participation). QR codes are used to distribute caches. Other lootables will be seeded around the player’s location per number of steps, using to public Google Places data.

10. Combat and lootable interaction are asynchronous for the player, so he can explore the world with a destination in mind and check game when he chooses.

11. Returning back to the Town can be attempted at anytime. If the player returns to Town, steps will stop filling the Action Bar. If combat encounters are active, the player must resolve them before he safely arrives to town. 

12. Each night, an increasingly large wave of Monsters will attack the town.
Players may steal from other homes when their target is outside of Town

13. Continue coins are an important smoothing mechanic for player errors. Sell to support game's ongoing costs.  
