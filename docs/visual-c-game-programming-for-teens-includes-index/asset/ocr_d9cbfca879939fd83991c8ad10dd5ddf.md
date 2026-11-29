![](bbox=[0.107, 0.102, 0.783, 0.506])

Figure 14.9 A "Long Bow" item has been added to a dungeon tile.

To add items to the dungeon automatically based on tile properties adds a huge element of design power to the game engine! The code to search for the "ITEM" flag and add the associated item to the dungeon will be similar to the code used to position the player. But instead of breaking when the first item is found, as was done with the player spawn tile, this code needs to keep going and scan the tile records of the entire level. See Figure 14.10.

```
for (int y = 0; y < 128; y++)
{
    for (int x = 0; x < 128; x++)
    {
        Item it = null;
        Level.tilemapStruct tile = game.World.getTile(x, y);
        if (tile.data1.ToUpper() == "ITEM" && tile.data2 != "")
        {

```