```
//print da stats
game.Print(0, 0, "Scroll " + level.ScrollPos.ToString());
game.Print(250, 0, "Frame rate " + frameRate.ToString());
game.Print(500, 0, "Visible trees " + treesVisible.
    ToString() + " /100");

//refresh window
game.Update();
Application.DoEvents();
}
else
{
    //throttle the cpu
    Thread.Sleep(1);
}
}
}
```

There is one limitation to this first attempt at adding a playable character—due to the way in which the scroller works, we can't move the character all the way into the corner of the game world. The character sprite is fixed to the center of the screen. This will be remedied in the next chapter with some clever code!

# LEVEL UP!

We have made quite a bit of positive progress in this chapter with some key features needed for a full-blown RPG. Although a few trees and an animated character don't seem like much to go on so far, we have laid the foundation for the interactive aspects of the game with the meager code in this chapter. Soon, we will be tapping into the data fields of the level data and positioning objects in the game world based on data entered in the level editor, which really makes for the start of a solid data-driven game. The subjects we have covered here are the core of the game that will be expanded upon even further in the next chapter.