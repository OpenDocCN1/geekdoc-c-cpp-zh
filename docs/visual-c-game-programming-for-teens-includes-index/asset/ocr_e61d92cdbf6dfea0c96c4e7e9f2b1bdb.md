```
//return bottom center position of hero sprite
//where feet are touching ground
private Point Herofeet()
{
    return new Point((int)(hero.X + 32), (int)(hero.Y + 32 + 16));
}
}
}
```

# # LEVEL UP!

This chapter saw some dramatic improvements to both the Level class and the Dungeon Crawler game engine code, with the addition of code to detect collidable tiles, and code to make portals active, allowing us to teleport the player to a new location. Although the level editor provides the "portalfile" field to enable teleporting to a position in a different level file, we will reserve that feature for later. Believe it or not, we now have a game world that is suitable as an environment for the Dungeon Crawler game! That means we can shift focus from the game world and level editing over to a new subject—people and monsters!