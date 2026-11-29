```
}
}

//left key movement
if (keyState.left)
{
    if (hero.X > 400 - 48) hero.X -= steps;
    else
    {
        pos.X -= steps;
        if (pos.X <= 0) hero.X -= steps;
    }
}
```

```
//right key movement
else if (keyState.right)
{
    if (hero.X < 400 - 48) hero.X += steps;
    else
    {
        pos.X += steps;
        if (pos.X >= (127 - 25) * 32) hero.X += steps;
    }
}
```

```
//update scroller position
level.ScrollPos = pos;
level.Update();

//draw the tilemap
level.Draw(0, 0, 800, 600);
}
```

```
private void doHero()
{
    //limit player sprite to the screen boundary
    if (hero.X < 32) hero.X = -32;
    else if (hero.X > 800 - 65) hero.X = 800 - 65;

    if (hero.Y < -48) hero.Y = -48;
```