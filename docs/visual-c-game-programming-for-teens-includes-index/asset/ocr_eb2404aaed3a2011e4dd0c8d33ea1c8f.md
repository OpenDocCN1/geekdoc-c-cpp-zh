solution, although *simpler*, is that the startup is math heavy—you have to calculate the *angle* from the player to the monster using sine and cosine, which comes out as X and Y velocity values.

# Note

For a detailed description of the Bresenham line algorithm, including historical details, take a look at this Wikipedia article: http://en.wikipedia.org/wiki/Bresenham's_line_algorithm.

For a working example, any kind of object will do, so I’ve stripped out everything but the essentials, leaving in just enough of the game so that treasure items are visible as the player walks around, but they can’t be picked up. Here is a function, `objectsVisibleLOS()`, that treats the tilemap as pixels while calculating a Bresenham line between the player and any other tile location.

The `objectsVisibleLOS()` function is self-contained, calculating the player’s tile position automatically, and only requires one parameter—the *relative* location on the screen (in pixel coordinates). Since objects beyond the viewport will be culled anyway, only objects in the viewport need to be tested for line of sight. The Line of Sight demo project demonstrates the technique, as shown in Figure 15.2.

```
private bool objectsVisibleLOS(PointF target)
{
    //get player's tile position
    Point p0 = new Point((int)game.Hero.FootPos.X-8,
        (int)game.Hero.FootPos.Y);
    Point line0 = p0;

    //get target tile position
    Point p1 = new Point((int)target.X, (int)target.Y);
    Point line1 = p1;

    //begin calculating line
    bool steep = Math.Abs(p1.Y - p0.Y) > Math.Abs(p1.X - p0.X);
    if (steep)
    {
        //swap points due to steep slope
        Point tmpPoint = new Point(p0.X,p0.Y);
        p0 = new Point(tmpPoint.Y, tmpPoint.X);
    }
```