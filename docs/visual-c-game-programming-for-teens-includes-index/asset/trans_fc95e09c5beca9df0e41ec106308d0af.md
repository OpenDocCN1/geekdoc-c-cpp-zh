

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

## 添加树木

本章的第一个示例项目将向游戏关卡添加随机树木——或者，至少让树木看起来已被添加。实际上，这些树只是在特定位置绘制在瓦片地图滚动器之上，旨在显得位于关卡中。向游戏世界添加交互对象的第一步涉及随滚动器真实移动它们，并绘制视图中的对象，而不绘制当前视口之外的任何对象（当前视口是关卡中的滚动位置加上窗口的宽度和高度）。首先，我们需要对 Sprite 类进行一些改进，之后再处理随机树木。我们可以使用此代码在随机位置向游戏世界或地牢添加任何对象。但更重要的是，这个实验教会我们一项宝贵技能：使用列表在运行时添加对象。使用关卡编辑器中的瓦片数据或手动放置，向地牢关卡添加宝箱很容易，但在运行时添加宝藏则是另一回事！这就是我们需要学习如何做到的事情。

## 修改 Sprite.cs

事实证明，我们需要对第 3 章中引入的 Sprite 类进行一些新的改进。这些更改并非因为当时缺乏远见，而是因为随着游戏代码工作的进展，需求发生了变化。要预见未来的需求及其所需的更改——多功能性在软件开发中很重要！Sprite 类需要 Draw() 方法的新版本。添加该方法的第二个版本将在类中重载 Draw()，使其具有更多功能，但我们必须小心，不要在此过程中破坏任何现有代码。具体来说，我需要能够基于精灵当前的动画帧，将精灵的副本绘制到屏幕上的任何位置，而不改变精灵的位置。这就需要一个新的 Draw() 函数，它接受屏幕坐标。供参考，以下是现有的 Draw() 函数：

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

以下是新添加的内容：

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

## 添加树木

现在我们有了新的 Level 类以及 Game 和 Sprite 类的修改版本，终于可以介绍一个涉及游戏世界中交互对象的新示例了。在这个示例中，这些对象暂时还不能真正交互！随机树木将可见，并且看起来会随瓦片一起滚动。随机树木演示程序对游戏循环进行了优化，添加了游戏关卡渲染器（通过 Level 类），以及一个散布在游戏关卡左上角随机位置的树精灵链表（因此我们不需要移动很远就能看到所有树木——但将树木散布到整个关卡非常容易）。树景观对象的源图像如图 8.2 所示。演示中使用的图像每个都是 64x64 像素大小。对于这个演示，我切换到了一个带有水和一些小径的草地关卡，以暂时摆脱常见的地牢墙壁。对于地牢主题，我们可以用石头、碎石、用过的火把、破损武器等替换树木。

我们将在这个示例中使用一个世界地图关卡，因为在开阔地形上移动更容易，而且树木能够说明这个概念

