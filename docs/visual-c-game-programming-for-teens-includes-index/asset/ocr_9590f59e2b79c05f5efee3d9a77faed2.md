Next up, we have the core drawing functions used by the editor. A primary function, drawTileNumber(), is used by the others and is therefore highly reusable. This function also handles the special data information (Collidable, Data1, and the Tile # values), so if you wanted to add more information to the editor window, this is where you can make those changes (or additions).

```
public void drawTileNumber(int x, int y, int tile)
{
    //save tilemap data
    tilemap[y * mapSize + x].tilenum = tile;

    //draw tile
    int sx = (tile % paletteColumns) * 33;
    int sy = (tile / paletteColumns) * 33;
    int dx = x * 32;
    int dy = y * 32;
    Rectangle src = new Rectangle(sx, sy, 32, 32);
    Rectangle dst = new Rectangle(dx, dy, 32, 32);
    gfx.DrawImage(picPalette.Image, dst, src, GraphicsUnit.Pixel);

    //print tilenum
    if (menuViewShowTileNum.Checked)
    {
        if (tile > 0)
        gfx.DrawString(tile.ToString(), fontArial, Brushes.White,
        x * 32, y * 32);
    }

    //print data value
    if (showDataToolStripMenuItem.Checked)
    {
        string data = tilemap[y * mapSize + x].data1;
        gfx.DrawString(data, FontArial, Brushes.White, x * 32,
        y * 32 + 10);
    }

    //print collidable state
    if (showCollidableToolStripMenuItem.Checked)
    {
        bool collidable = tilemap[y * mapSize + x].collidable;
```