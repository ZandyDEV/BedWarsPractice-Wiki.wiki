![](https://imgur.com/ZQmWDXD.png)
# Download BedWars Practice configuration
BedWars Practice 1.8.8 / 1.12.2 configuration: [Download](https://mega.nz/file/bRcnmYiT#ktZ9SILaUN3lJ6VMLg9VPISqwEU4dR6ARpxapJ2NWQE)  
BedWars Practice 1.18.2 / 1.19.x configuration: [Download](https://mega.nz/file/aAEiTC7R#wbwjOziWGyai00Gbhzjn6aZYNNpG4UrNynIVIpUKCmg)

[Preconfigured Setup Tutorial (Click here)](https://www.youtube.com/watch?v=6y61SfJGk3M&ab_channel=BedWarsPracticeSpigotPlugin)

# Video Tutorial
[BedWars Practice Setup Tutorial (Click here)](https://bit.ly/3BSNJXn)

# Setup Tutorial
### Part 1
  - **How to setup the BedWars Practice Lobby**
    - Choose a location you would like it to act as the BedWars Practice lobby spawn. (It is used when players leave or join the server)
    - Your position when executing the command will reflect into the way players are spawned. (Including block standing and facing)
    - To set, use: `/bwpa setLobby`

### Part 2
**How to create a schematic for BedWars Practice**

  - **Before you start, here are some crucial informations regarding schematic creation:**
    - ALWAYS you should face SOUTH _(The starting point must be set with the player facing south, as well, viewing the end point)_
    - IF NOT, the plugin won’t behave as excepted.
    - When saving the schematic, your position must represent the way you want the player to spawn.
  - **Examples**:
    - If you’re going to save the schematic and below you is void, the player that will join the practice arena will be spawned there and thrown in void, resulting in bad behaviour.
    - If you’re going to save the schematic, facing in a weird position _(e.g. looking at the ground)_, the player that will join the practice arena will be spawned looking at the ground.  


**Optional information**:
  - When using `/bwpa schem load`, the schematic will load and paste at your current location. _(The schematic file must be present in ‘plugins/BedWarsPractice/Schematics’)_  


Steps:
1. How to set the positions:
    Here we have to create a cuboid region (similar to a world edit selection between two positions).  
    We go to the top right corner (or any position you would like), and type: `/bwpa schem pos 1`

    Afterwards, you must go to the OPPOSITE corner and type: `/bwpa schem pos 2`

    Good job! You’ve finished setting the positions.

2. How to save the schematic:
    First, place yourself the way you would like the players to spawn on the schematic.
    Then, type: `/bwpa schem save <schematic name>`
    Execution example: `/bwpa schem save MLG`

    You’ve finished setting up a schematic. Good luck setting all of them!  

**After you’ve finished creating all schematics, you must setup them.**

### Part 3
**How to setup a schematic for BedWars Practice**

**Steps:**
  1. Start the schematic setup by using `/bwpa setup set <schematic name>`  
  Execution example: `/bwpa setup set MLG`

  2. Next, set the ending positions _(in MLG case, the platform spawn region)_  
    **Bridging:**  
    - Go to the finishing island and set the positions _(similar to world edit cuboid regions)_.  
    - The cuboid must contain the location that once passed, marks the practice as finished.  
    **MLG:**  
    - Create a region in front of the spawning island and set the positions. _(Pay attention to the example to create the perfect configuration)_
    To set the position, use `/bwpa setup pos <1, 2, wand>`
    Execution example: `/bwpa setup pos 1`

 3. Save the arena by using `/bwpa setup save`

After you’ve finished setting up all schematics, you’re done!
To exit the schematic creation process, use `/bwpa schem leave`

Everything is set.
`Enjoy using the plugin!`

Consider evaluating the plugin and post a review reflecting your experience using this plugin.
In case you’ve encountered an Issue, please consider joining the support server on Discord, or leaving a private message on spigot regarding your issue.