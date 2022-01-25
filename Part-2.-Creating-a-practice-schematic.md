Before you start, here are some crucial informations regarding schematic creation:
   - The player should **ALWAYS** face **SOUTH** _(The starting point must be set with the player facing south, as well, viewing the end point)_ IF NOT, the plugin won’t behave as excepted.
   - When saving the schematic, your position must represent the way you want the player to spawn.
 
### e.g.
If you’re going to save the schematic and
 - bellow you is void, the player that will join the practice arena will be spawned there and thrown in void, resulting in bad behaviour.
 - you're facing in a weird position (e.g. looking at the ground), the player that will join the practice arena will be spawned looking at the ground.
 
### Optional information:
When using **`/bwpa schem load`**, the schematic will load and paste at your current location. _(The schematic file must be present in `plugins/BedWarsPractice/Schematics`)_  

### Steps:
How to set the positions:  
Here we have to create a cuboid region _(similar to a world edit selection between two positions)_.  
We go to the top right corner _(or any position you would like)_, and type: **`/bwpa schem pos 1`**. 

Afterwards, you must go to the OPPOSITE corner and type: **`/bwpa schem pos 2`**

Good job! You’ve finished setting the positions.

### How to save the schematic
First, place yourself the way you would like the players to spawn on the schematic  
Then, type: **`/bwpa schem save <schematic name>`**  
`Execution example:` **`/bwpa schem save MLG`**

You’ve finished setting up a schematic. Good luck setting all of them!  
After you’ve finished creating all schematics, you must configure them.

# Next up
Part 3. [Setting up a practice configuration](https://github.com/ZandyDEV/BedWarsPractice-Wiki/wiki/Part-3.-Setting-up-a-practice-configuration)