

接下来，我们来看编辑器使用的核心绘图函数。一个主要函数 drawTileNumber() 被其他函数调用，因此具有高度可重用性。此函数还处理特殊数据信息（Collidable、Data1 和 Tile # 值），因此如果你想向编辑器窗口添加更多信息，可以在此处进行更改（或添加）。

```csharp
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
        gfx.DrawString(data, fontArial, Brushes.White, x * 32,
        y * 32 + 10);
    }

    //print collidable state
    if (showCollidableToolStripMenuItem.Checked)
    {
        bool collidable = tilemap[y * mapSize + x].collidable;
        if (collidable)
            gfx.DrawString("C", fontArial, Brushes.White, x * 32 + 22,
                y * 32);
    }

    //save changes
    pictureBox1.Image = drawArea;
}
```

```csharp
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

```csharp
public void drawSelectedTile()
{
    drawTileNumber(gridx, gridy, selectedPaletteTile);
}
```

```csharp
public void hideSelectionBox()
{
    //erase old selection box
    int oldx = selectedTile.oldIndex % mapSize;
    int oldy = selectedTile.oldIndex / mapSize;
    drawTileNumber(oldx, oldy, tilemap[selectedTile.oldIndex].tilenum);
}
```

接下来的两个函数会影响编辑器窗口：在编辑模式下绘制选择框，以及在编辑器中选中某个瓦片时填充瓦片数据字段。

```csharp
public void drawSelectionBox(int gidx, int gidy)
{
    hideSelectionBox();

    //remember current tile
    selectedTile.oldIndex = selectedTile.index;

    //draw selection box around tile
    int dx = gridx * 32;
    int dy = gridy * 32;
    Pen pen = new Pen(Color.DarkMagenta, 2);
    Rectangle rect = new Rectangle(dx + 1, dy + 1, 30, 30);
    gfx.DrawRectangle(pen, rect);

    //save changes
    pictureBox1.Image = drawArea;
}
```

```csharp
private void clickDrawArea(MouseEventArgs e)
{
    switch (e.Button)
    {
        case MouseButtons.Left:
            if (radioDrawMode.Checked)
            {
                drawSelectedTile();
            }
        else
        {
            //show selected tile # for editing
            selectedTile.x = gridx;
            selectedTile.y = gridy;
            selectedTile.index = gridy * mapSize + gridx;
            txtTileNum.Text = tilemap[selectedTile.index].tilenum.
                ToString();

            txtData1.Text = tilemap[selectedTile.index].data1;
            txtData2.Text = tilemap[selectedTile.index].data2;
            txtData3.Text = tilemap[selectedTile.index].data3;
            txtData4.Text = tilemap[selectedTile.index].data4;
            chkCollidable.Checked = tilemap[selectedTile.index].
                collidable;
            chkPortal.Checked = tilemap[selectedTile.index].portal;
            txtPortalX.Text = tilemap[selectedTile.index].portalx.
                ToString();
            txtPortalY.Text = tilemap[selectedTile.index].portaly.
                ToString();
            txtPortalFile.Text = tilemap[selectedTile.index].
                portalfile;

            //draw selection box
            drawSelectionBox(gridx, gridy);
        }
        break;

        case MouseButtons.Right:
            if (radioDrawMode.Checked)
                drawTileNumber(gridx, gridy, 0); //erase
            break;
    }
}
```

我将与你分享的最后一段代码（涉及瓦片编辑）结束了我们对基本编辑器逻辑代码的介绍。编辑器窗口由名为 pictureBox1 的 PictureBox 控件处理。当你将鼠标移动到控件上时，会触发 MouseMove 事件，并由 pictureBox1_MouseMove() 事件方法进行处理。当我们将鼠标移动到瓦片地图上时，我们确实希望编辑器在鼠标移动时显示每个瓦片的相关信息。同样，在编辑器中单击某个瓦片，会导致当前选中的调色板瓦片绘制到该位置，或者如果处于编辑模式，则会高亮显示编辑器窗口中的该瓦片，以便编辑该瓦片的数据字段。请注意，此代码的错误处理不多，因此请经常保存你的关卡！

```csharp
private void pictureBox1_MouseClick(object sender, MouseEventArgs e)
{
    clickDrawArea(e);
}

private void pictureBox1_MouseMove(object sender, MouseEventArgs e)
{
    gridx = e.X / 32;
    gridy = e.Y / 32;
    mousex = e.X;
    mousey = e.Y;
    lblMouseInfo.Text = "CURSOR " + e.X.ToString() + "," +
        e.Y.ToString() + " - GRID " + gridx.ToString() + "," +
        gridy.ToString();

    if (radioDrawMode.Checked)
    {
        int index = gridy * mapSize + gridx;
        txtTileNum.Text = tilemap[index].tilenum.ToString();
        txtData1.Text = tilemap[index].data1;
        txtData2.Text = tilemap[index].data2;
        txtData3.Text = tilemap[index].data3;
        txtData4.Text = tilemap[index].data4;
        chkCollidable.Checked = tilemap[index].collidable;
        chkPortal.Checked = tilemap[index].portal;
        txtPortalX.Text = tilemap[index].portalx.ToString();
        txtPortalY.Text = tilemap[index].portaly.ToString();
        txtPortalFile.Text = tilemap[index].portalfile;
    }
    clickDrawArea(e);
}
```

```csharp
private void Form1_Load(object sender, EventArgs e){}
```

```csharp
private void palette_MouseMove(object sender, MouseEventArgs e)
{
    if (e.X < paletteColumns * 33)
    {
        gridx = e.X / 33;
        gridy = e.Y / 33;
        paletteIndex = gridy * paletteColumns + gridx;
        lblTileInfo.Text = "TILE #" + paletteIndex + " : " +
            gridx.ToString() + " , " + gridy.ToString();
        lblSelected.Text = "SELECTED: " + selectedPaletteTile.
            ToString();
    }
}
```

```csharp
private void palette_MouseClick(object sender, MouseEventArgs e)
{
    if (e.X < paletteColumns * 33)
    {
        gridx = e.X / 33;
        gridy = e.Y / 33;

        switch (e.Button)
        {
            case MouseButtons.Left:
                selectedPaletteFile = gridy * paletteColumns + gridx;
                setSelectedTile();
                break;
        }
    }
}
```

那么，接下来最重要的问题——加载和保存呢？在选择和编辑瓦片地图后，这绝对是关卡编辑器中最重要的功能！好吧，如果你以前从未尝试过使用 XML 文件加载或保存数据，那么这对你的帮助将不仅限于这个关卡编辑器项目，因为在 Visual C# 或 Visual Basic 的 .NET 环境中使用 XML 非常普遍，而了解如何读写 XML 是一项宝贵的技能。这里还有几个我尚未解释的先决条件，但它们是 GUI 的一部分——必须将 OpenFileDialog 和 SaveFileDialog 控件添加到窗体中，并且它们应该命名为 openFileDialog1 和 saveFileDialog1。读取 XML 文件的关键是一个名为 XmlDocument 的类，在 XmlNodeList、XmlNode 和 XmlElement 的协助下进行。这些类共同工作以检索 XML 数据并使其易于读取。

```csharp
//helper function for loadTilemapfile
private string getElement(string field, ref XmlElement element)
{
    string value = "";
    try
    {
        value = element.GetElementsByTagName(field)[0].InnerText;
    }
    catch (Exception e)
    {
        Console.WriteLine(e.Message);
    }
    return value;
}
```

