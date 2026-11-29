such a simple 2D demo. The problem was not the drawing code but the timer. We'll correct that now. If 16 ms have not transpired so that it's time to draw, then we tell the current thread to sleep for 1 ms. This has the effect of allowing the processor core to rest if the game is idling for that short time period. 16 ms is an extremely small amount of time in human terms, but for the computer it's enough time to read a whole book! The else statement in the code below kicks in if 16 ms have not yet transpired.

```
else
{
    Thread.Sleep(1);
}
```

# New Level Class

The tilemap scrolling code has reached a level of critical mass where it's no longer possible to manage it all with global variables and methods—it's time to move all of this code into a class. This will clean up the main source code file for our projects significantly! The new Level class will have quite a few private variables, public properties, and public methods. All of the complex code will be hidden and the scroller will function in a turn-key fashion: simply load up a level file, and then call Update() and Draw() regularly. You will recognize all of the variables and functions present in the previous chapter's example projects, but now they are packaged nicely into the Level.cs file. There is no new code here—this is all just the same code we've already seen, organized into a class.

```
public class Level
{
    public struct tilemapStruct
    {
        public int tilenum;
        public string data1;
        public string data2;
        public string data3;
        public string data4;
        public bool collidable;
        public bool portal;
        public int portalx;
        public int portaly;
        public string portalfile;
```