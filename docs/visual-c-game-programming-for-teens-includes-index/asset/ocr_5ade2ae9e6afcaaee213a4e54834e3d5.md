```
if (collidable)
    gfx.DrawString("C", fontArial, Brushes.White, x * 32 + 22,
        y * 32);
}

//save changes
pictureBox1.Image = drawArea;
}
```

```
public void redrawTilemap()
{
    for (int index = 0; index < mapSize * mapSize; index++)
    {
        int value = tilemap[index].tilenum;
        int x = index % mapSize;
        int y = index / mapSize;
        drawTileNumber(x, y, value);
    }
}
```

```
public void drawSelectedTile()
{
    drawTileNumber(gridx, gridy, selectedPaletteTile);
}
```

```
public void hideSelectionBox()
{
    //erase old selection box
    int oldx = selectedTile.oldIndex % mapSize;
    int oldy = selectedTile.oldIndex / mapSize;
    drawTileNumber(oldx, oldy, tilemap[selectedTile.oldIndex].tilenum);
}
```

The next two functions affect the editor window, drawing the selection box (when in Edit mode) and filling the tile data fields when a tile is selected in the editor.

```
public void drawSelectionBox(int gidx, int gidy)
{
    hideSelectionBox();
}
```