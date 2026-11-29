![](bbox=[0.106, 0.103, 0.23, 0.183])

# Figure 9.3 Isolating the player sprite's “foot” contact with the ground.

program looks at that coordinate as a position relative to the scroll position and then retrieves the data for the tile at that location. Figure 9.4 shows information about the portal tile the player is standing on—note the message in the upper-left corner of the window.

In the game, it’s up to you how the portals will work. You can make them automatically teleport the player just by merely walking on the tile, or you can require the player to take some action—perhaps using an item to trigger the

![](bbox=[0.106, 0.446, 0.783, 0.843])

# Figure 9.4 Detecting when the player walks on a portal tile.