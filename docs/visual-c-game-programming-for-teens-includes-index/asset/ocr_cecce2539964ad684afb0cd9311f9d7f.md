![](bbox=[0.106, 0.104, 0.876, 0.506])

Figure 14.2 Setting a new spawn point in the editor.

```
Point target = new Point(0, 0);
bool found = false;
for (int y = 0; y < 128; y++)
{
    if (found) break;
    for (int x = 0; x < 128; x++)
    {
        target = new Point(x-1, y-1);
        Level.tilemapStruct tile = level.getTile(x,y);
        if (tile.data1.ToUpper() == "ENTRY*")
        {
            found = true;
            game.Hero.Position = new Point(
            target.X * 32, target.Y * 32-16);
            break;
        }
    }
}
```