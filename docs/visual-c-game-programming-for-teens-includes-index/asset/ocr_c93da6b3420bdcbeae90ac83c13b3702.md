+   - Player spawn
+   - Treasure caches
+   - Monster spawns

# ## PLAYER SPAWN

The first thing I want to address is the entrance to the dungeon. In most of the examples so far we have been using just a generic overworld scene with grass and dirt tiles without enforcing collision with solid tiles (i.e., walls), despite collision at the player’s feet already working. So, where does the player begin? Since a dungeon will be made up of many levels, there must be a door or staircase or other type of portal object that allows the player to move from one level to the next. It seems intuitive that the “downward” staircase on level one should correspond with the player’s starting location below on level two, as far as orientation is concerned. But, there is no requirement that every level have the same dimensions! We have the potential for _huge_ levels with the dimensions that the level editor supports.

Some game designers (like yourself?) might really enjoy creating a large level using that much space. As a demonstration game, I will not be working very hard to make creative and cunning level designs—I just need to show _you_ how they work, so _you_ can create creative ingenious gameplay designs for players to enjoy! So, my example levels will be small and to the point, enough to give you guidance on how things work, without trying to pretend that my example game is production quality, so to speak.

> > **Tip**
> > Remember, you can replace the artwork used for the dungeon level by simply replacing the palette image as long as the tiles are compatible with the level (walls = walls, floors = floors, etc.). The sample art used here is just a sample to show what is possible!

# ## Dungeon Entrance

The player spawn point in a dungeon level should represent a ladder or stairway _up_ to the next level, and the goal should be to find the next opening _down_ to go to the next level. This means we need to spawn the player at a specific location in