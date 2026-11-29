```
```
{
//fill the scroll buffer only when moving
if (p_scrollPos != p_oldScrollPos)
{
    p_oldScrollPos = p_scrollPos;

//validate X range
if (p_scrollPos.X < 0) p_scrollPos.X = 0;
if (p_scrollPos.X > (127 - p_windowSize.Width) * p_tileSize)
    p_scrollPos.X = (127 - p_windowSize.Width) * p_tileSize;

//validate Y range
if (p_scrollPos.Y < 0) p_scrollPos.Y = 0;
if (p_scrollPos.Y > (127 - p_windowSize.Height) * p_tileSize)
    p_scrollPos.Y = (127 - p_windowSize.Height) * p_tileSize;

//calculate sub-tile size
p_subtile.X = p_scrollPos.X % p_tileSize;
p_subtile.Y = p_scrollPos.Y % p_tileSize;

//fill scroll buffer with tiles
int tilenum, sx, sy;
for (int x = 0; x < p_windowSize.Width + 1; x++)
    for (int y = 0; y < p_windowSize.Height + 1; y++)
    {
        sx = (int)p_scrollPos.X / p_tileSize + x;
        sy = (int)p_scrollPos.Y / p_tileSize + y;
        tilenum = p_tilemap[sy * 128 + sx].tilenum;
        drawTileNumber(x, y, tilenum);
    }
}
}
```
```

```
```
public void drawTileNumber(int x, int y, int tile)
{
    int sx = (tile % p_columns) * (p_tileSize + 1);
    int sy = (tile / p_columns) * (p_tileSize + 1);
    Rectangle src = new Rectangle(sx, sy, p_tileSize, p_tileSize);
    int dx = x * p_tileSize;
    int dy = y * p_tileSize;
```
```