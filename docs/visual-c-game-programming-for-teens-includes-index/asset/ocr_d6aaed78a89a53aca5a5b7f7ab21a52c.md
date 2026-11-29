```
int tilex = (int)(level.ScrollPos.X + feet.X) / 32;
int tiley = (int)(level.ScrollPos.Y + feet.Y) / 32;
Level.tilemapStruct ts = level.getTile(tilex, tiley);
game.Print(0, y, "Tile " + tilex.ToString() + "," +
    tiley.ToString() + " = " + ts.tilenum.ToString());
y += 20;
if (ts.collidable)
{
    game.Print(0, y, "Collidable");
    y += 20;
}

if (ts.portal)
{
    game.Print(0, y, "Portal to " + ts.portalx.ToString() +
        "," + ts.portaly.ToString());
    portalFlag = true;
    portalTarget = new Point(ts.portalx - feet.X / 32,
        ts.portaly - feet.Y / 32);
    y += 20;
}
else
    portalFlag = false;

//highlight collision areas around player
game.Device.DrawRectangle(Pens.Blue, hero.Bounds);
game.Device.DrawRectangle(Pens.Red, feet.X + 16 - 1,
    feet.Y + 16 - 1, 2, 2);
game.Device.DrawRectangle(Pens.Red, feet.X, feet.Y, 32, 32);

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
```