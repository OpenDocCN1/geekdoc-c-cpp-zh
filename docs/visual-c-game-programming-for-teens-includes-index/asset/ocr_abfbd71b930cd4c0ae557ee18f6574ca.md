changes must be made to the Level class to make this work. Another Bitmap variable is needed to handle the dark tiles:

```
private Bitmap p_bmpTilesDark;
```

The loadPalette() function is modified to require both palette filenames:

```
public bool loadPalette(string lightTiles, string darkTiles, int columns)
{
    p_columns = columns;
    try {
        p_bmpTiles = new Bitmap(lightTiles);
        p_bmpTilesDark = new Bitmap(darkTiles);
        fillScrollBuffer();
    }
    catch (Exception) { return false; }
    return true;
}
```

The function fillScrollBuffer() draws the tiles representing the current scroll buffer. This function is called only when the player moves one full tile width or height (32 pixels), at which point the buffer must be re-filled with tiles at the new scroll position. This function, in turn, calls on a helper called drawTile-Number(), to actually do the physical drawing of the tile image. This function has not changed since the Level class was originally created.

```
private void fillScrollBuffer()
{
    Point currentTile = new Point((int)p_scrollPos.X / p_tileSize,
                                  (int)p_scrollPos.Y / p_tileSize);

    for (int tx = 0; tx < p_windowSize.Width + 1; tx++)
    {
        for (int ty = 0; ty < p_windowSize.Height + 1; ty++)
        {
            int rx = currentTile.X + tx;
            int ry = currentTile.Y + ty;
            int tilenum = p_tilemap[ry * 128 + rx].tilenum;

            Point playerPos = p_game.Hero.GetCurrentTilePos();
            if ((Math.Abs(rx - (playerTile.X + currentTile.X)) <= 3) &&
                (Math.Abs(ry - (playerTile.Y + currentTile.Y)) <= 3))
```