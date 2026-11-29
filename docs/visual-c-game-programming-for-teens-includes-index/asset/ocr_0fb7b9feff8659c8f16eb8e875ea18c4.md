```
//create font
fontArial = new Font("Arial", 18);
//load tiles bitmap
bmpTiles = new Bitmap("palette.bmp");
//load the tilemap
loadTilemapFile("level1.level");
drawTilemap();
}
```

The drawTilemap() function assumes we have an 800x600 display. (800 / 32 = 25 tiles across, and 600 / 32 = 19 tiles down.)

```
private void drawTilemap()
{
    int tilenum, sx, sy;
    for (int x = 0; x < 25; x++)
    for (int y = 0; y < 19; y++)
    {
        sx = (int)scrollPos.X + x;
        sy = (int)scrollPos.Y + y;
        tilenum = tilemap[sy * 128 + sx].tilenum;
        drawTileNumber(x, y, tilenum);
    }
}
//print scroll position
string text = "Scroll " + scrollPos.ToString();
gfxSurface.DrawString(text, fontArial, Brushes.White, 10, 10);
}
```

The drawTileNumber() function uses the modulus operator to draw a tile from the tile palette image (which looks like a vertical strip of five tiles across, shown in the previous chapter). This function does not handle partial-tile scrolling as discussed, but does use the same modulus operator for a similar purpose of drawing a tile out of a source image. The same function can be found in the level editor's source code.

```
public void drawTileNumber(int x, int y, int tile)
{
    //draw tile
```