
```csharp
public tilemapStruct getTile(int index)
{
    return p_tilemap[index];
}
```

```csharp
//get/set scroll position by whole tile position
public Point GridPos
{
    get {
        int x = (int)p_scrollPos.X / p_tileSize;
        int y = (int)p_scrollPos.Y / p_tileSize;
        return new Point(x, y);
    }
    set {
        float x = value.X * p_tileSize;
        float y = value.Y * p_tileSize;
        p_scrollPos = new PointF(x, y);
    }
}
```

```csharp
//get/set scroll position by pixel position
public PointF ScrollPos
{
    get { return p_scrollPos; }
    set { p_scrollPos = value; }
}
```

```csharp
public bool loadTilemap(string filename)
{
    try {
        XmlDocument doc = new XmlDocument();
        doc.Load(filename);
        XmlNodeList nodelist = doc.GetElementsByTagName("tiles");
        foreach (XmlNode node in nodelist)
        {
            XmlElement element = (XmlElement)node;
            int index = 0;
            tilemapStruct ts;
            string data;
            //read data fields from xml
            data = element.GetElementsByTagName("tile")[0].
                InnerText;
            index = Convert.ToInt32(data);
            data = element.GetElementsByTagName("value")[0].
                InnerText;
            ts.tileNum = Convert.ToInt32(data);
            data = element.GetElementsByTagName("data1")[0].
                InnerText;
            ts.data1 = Convert.ToString(data);
            data = element.GetElementsByTagName("data2")[0].
                InnerText;
            ts.data2 = Convert.ToString(data);
            data = element.GetElementsByTagName("data3")[0].
                InnerText;
            ts.data3 = Convert.ToString(data);
            data = element.GetElementsByTagName("data4")[0].
                InnerText;
            ts.data4 = Convert.ToString(data);
            data = element.GetElementsByTagName("collidable")[0].
                InnerText;
            ts.collidable = Convert.ToBoolean(data);
            data = element.GetElementsByTagName("portal")[0].
                InnerText;
            ts.portal = Convert.ToBoolean(data);
            data = element.GetElementsByTagName("portalx")[0].
                InnerText;
            ts.portalx = Convert.ToInt32(data);
            data = element.GetElementsByTagName("portaly")[0].
                InnerText;
            ts.portaly = Convert.ToInt32(data);
            data = element.GetElementsByTagName("portalfile")[0].
                InnerText;
            ts.portalfile = Convert.ToString(data);

            //store data in tilemap
            _tilemap[index] = ts;
        }
    }
    catch (Exception es)
    {
        MessageBox.Show(es.Message);
        return false;
    }
    return true;
}
```

```csharp
public bool loadPalette(string filename, int columns)
{
    p_columns = columns;
    try
    {
        _bmpTiles = new Bitmap(filename);
    }
    catch (Exception ex)
    {
        return false;
    }
    return true;
}
```

```csharp
public void Update()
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

```csharp
public void drawTileNumber(int x, int y, int tile)
{
    int sx = (tile % p_columns) * (p_tileSize + 1);
    int sy = (tile / p_columns) * (p_tileSize + 1);
    Rectangle src = new Rectangle(sx, sy, p_tileSize, p_tileSize);
    int dx = x * p_tileSize;
    int dy = y * p_tileSize;
    p_gfxScrollBuffer.DrawImage(p_bmpTiles, dx, dy, src,
        GraphicsUnit.Pixel);
}
```

```csharp
public void Draw(Rectangle rect)
{
    Draw(rect.X, rect.Y, rect.Width, rect.Height);
}
```

```csharp
public void Draw(int width, int height)
{
    Draw(0, 0, width, height);
}
```

```csharp
public void Draw(int x, int y, int width, int height)
{
    Rectangle source = new Rectangle((int)p_subtile.X,
        (int)p_subtile.Y, width, height);
    p_game.Device.DrawImage(p_bmpScrollBuffer, x, y, source,
        GraphicsUnit.Pixel);
}
```

## Adding Trees

The first example project in this chapter will add random trees to the game level—or, at least, make it seem that trees have been added. Actually, the trees are just drawn over the top of the tilemap scroller at a specific location meant to appear to be in the level. The first step to adding interactive objects to the game world involves moving them realistically with the scroller, and drawing those objects that are in view while not drawing any object that is outside the current viewport (which is the scroll position in the level plus the width and height of the window). First, we need to make some improvements to the Sprite class, then we’ll get to the random trees afterward. We can use this code to add any object to the game world or dungeon at a random location. But, more importantly, this experiment teaches us an invaluable skill: adding objects at runtime using a list. It’s easy to add a treasure chest to a dungeon level, using tile data in the level editor, or by manually placing it, but adding treasure at runtime is another matter! That’s what we need to learn how to do.

## Modifying Sprite.cs

It turns out that we need to make some new improvements to the Sprite class introduced back in Chapter 3. The changes are needed not because of a lack of foresight back then, but because of changing needs as work on our game code progresses. Expect future needs and the changes they will require—versatility is important in software development! The Sprite class needs a new version of the Draw() method. Adding a second version of the method will overload Draw() in the class, giving it more features, but we must be careful not to disrupt any existing code in the process. Specifically, I need to be able to draw a copy of a sprite, based on its current animation frame, to any location on the screen, without changing the sprite’s position. That calls for a new Draw() function that accepts screen coordinates. For reference, here is the existing Draw() function:

```csharp
public void Draw()
{
    Rectangle frame = new Rectangle();
    frame.X = (p_currentFrame % p_columns) * p_size.Width;
    frame.Y = (p_currentFrame / p_columns) * p_size.Height;
    frame.Width = p_size.Width;
    frame.Height = p_size.Height;
    p_game.Device.DrawImage(p_bitmap, Bounds, frame, GraphicsUnit.Pixel);
}
```

And here is the new addition:

```csharp
public void Draw(int x, int y)
{
    //source image
    Rectangle frame = new Rectangle();
    frame.X = (p_currentFrame % p_columns) * p_size.Width;
    frame.Y = (p_currentFrame / p_columns) * p_size.Height;
    frame.Width = p_size.Width;
    frame.Height = p_size.Height;

    //target location
    Rectangle target = new Rectangle(x, y, p_size.Width, p_size.Height);

    //draw sprite
    p_game.Device.DrawImage(p_bitmap, target, frame, GraphicsUnit.Pixel);
}
```

## Adding the Trees

Now that we have a new Level class and modified versions of the Game and Sprite classes, we can finally go over a new example involving interactive objects in the game world. In this example, the objects won't exactly be interactive—yet! The random trees will be visible and will seem to scroll with the tiles. The Random Tree demo program includes optimizations to the game loop, with the addition of the game level renderer (via the Level class), and a linked list of tree sprites that are scattered randomly around the upper-left corner of the game level (so we don't have to move very far to see them all—but it is very easy to scatter the trees throughout the entire level). The source image for the tree scenery objects is shown in Figure 8.2. The images used in the demo are each 64x64 pixels in size. For this demo, I've switched to a grassy level with water and some trails to take a short break from the usual dungeon walls. For the dungeon motif, we could replace the trees with stones, rubble, used torches, broken weapons, and so on.

We are going to work on an over-world level for this example because it's easier to move around on wide-open terrain and the trees illustrate the concept
