```
}
//down key movement
else if (p_game.keyState.down)
{
    if (p_game.Hero.Y < 300 - 48)
    {
        //p_oldPlayerPos = p_game.Hero.Position;
        p_game.Hero.Y += steps;
    }
    else
    {
        //p_oldScrollPos = p_scrollPos;
        p_scrollPos.Y += steps;
        if (p_scrollPos.Y >= (127 - 19) * 32)
            p_game.Hero.Y += steps;
    }
}
```

```
//left key movement
if (p_game.keyState.left)
{
    if (p_game.Hero.X > 400 - 48)
    {
        //p_oldPlayerPos = p_game.Hero.Position;
        p_game.Hero.X -= steps;
    }
    else
    {
        //p_oldScrollPos = p_scrollPos;
        p_scrollPos.X -= steps;
        if (p_scrollPos.X < 0)
            p_game.Hero.X -= steps;
    }
}
```

```
//right key movement
else if (p_game.keyState.right)
{
    if (p_game.Hero.X < 400 - 48)
    {
```