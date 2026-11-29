+   - Line of sight
+   - Torch light radius
+   - Scrolller optimizations
+   - Lua script language
+   - Finishing touches

# GOING DEEPER

Everything is starting to really take shape in the dungeon crawler engine. Now we can add treasure and items and monsters in code or via the level editor data. The monsters aren't too bright yet, but they just need some A.I. code to make them move and attack which will be handled in the last chapter. There's one big issue that I want to address because it's a stable of this genre—line of sight.

A really complex game engine would hide everything that isn't directly in the player's line of sight. We could create a node search system to determine whether an object or monster is visible to the player, and then hide them if they are behind a wall or around a corner. But, I was thinking about a simpler way to handle line of sight. Well, simple is a relative term; what I think of as simple, you might have a hard time understanding, and vice versa! How do you tell when something is in view? Well, the only practical way to handle that is to use the collidable property, because we have no other way of identifying walls or obstacles. Collidable could be used for a small statue or water fountain or something solid that you can see past but not walk through, so there are potential problems with collidable, but in general—and for our game—collidable is only really used for wall tiles that are impassable.

# Line of Sight (Ray Casting)

Our code already checks to see when an object should be drawn when it is in the current scrolling viewport. But, an item or monster is still drawn even if one or more walls separate them from the player sprite! Wouldn't it be really great if objects only came into view when nothing is obstructing your line of sight? That would make a big difference in the gameplay, add to replay value, and quite simply, make the game more scary!