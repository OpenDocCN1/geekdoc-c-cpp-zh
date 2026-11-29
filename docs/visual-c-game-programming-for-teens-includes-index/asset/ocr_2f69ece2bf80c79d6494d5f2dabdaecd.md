a collidable tile, then the sprite is moved back to the previous step—and the sprite will simply stop moving in that direction even if the player holds down the movement key.

The Level class will be modified to make collision a little easier, and at the same time, the old code in doScrolling() will be moved into Level.Update() now that this code is well established and fully tested, to make movement and the scroller somewhat automatic. In our usual doScroller() function, a call to Level.Update() and Level.Draw() will be made, and that will take care of it. (There will be some additional code in Level to make it all work—refer to the project sources for the complete listing.)

```
```csharp
private PointF p_oldScrollPos;
private PointF p_oldPlayerPos;
```
```

The Update() function now incorporates all of the scrolling logic, and now calls on a new helper function, fillScrollBuffer().

```
```csharp
public void Update()
{
    int steps = 4;

    p_oldScrollPos = p_scrollPos;
    p_oldPlayerPos = p_game.Hero.Position;

    //up key movement
    if (p_game.keyState.up)
    {
        if (p_game.Hero.Y > 300 - 48)
        {
            //p_oldPlayerPos = p_game.Hero.Position;
            p_game.Hero.Y -= steps;
        }
        else
        {
            //p_oldScrollPos = p_scrollPos;
            p_scrollPos.Y -= steps;
            if (p_scrollPos.Y <= 0)
                p_game.Hero.Y -= steps;
        }
    }
}
```
```