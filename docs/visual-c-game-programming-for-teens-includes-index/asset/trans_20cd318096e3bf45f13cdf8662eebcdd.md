

```csharp
public class Level
{
    public struct tilemapStruct
    {
        public int tilenum;
        public string data1;
        public string data2;
        public string data3;
        public string data4;
        public bool collidable;
        public bool portal;
        public int portalx;
        public int portaly;
        public string portalfile;
    }

    private Game p_game;
    private Size p_mapSize = new Size(0, 0);
    private Size p_windowSize = new Size(0, 0);
    private int p_tileSize;
    private Bitmap p_bmpTiles;
    private int p_columns;
    private Bitmap p_bmpScrollBuffer;
    private Graphics p_gfxScrollBuffer;
    private tilemapStruct[] p_tilemap;
    private PointF p_scrollPos = new PointF(0, 0);
    private PointF p_subtile = new PointF(0, 0);
    private PointF p_oldScrollPos = new PointF(-1, -1);

    public Level(ref Game game, int width, int height, int tileSize)
    {
        p_game = game;
        p_windowSize = new Size(width, height);
        p_mapSize = new Size(width * tileSize, height * tileSize);
        p_tileSize = tileSize;

        //create scroll buffer
        p_bmpScrollBuffer = new Bitmap(p_mapSize.Width + p_tileSize,
            p_mapSize.Height + p_tileSize);
        p_gfxScrollBuffer = Graphics.FromImage(p_bmpScrollBuffer);

        //create tilemap
        p_tilemap = new tilemapStruct[128 * 128];
    }

    public tilemapStruct getTile(PointF p)
    {
        return getTile((int)(p.Y * 128 + p.X));
    }

    public tilemapStruct getTile(int pixelX, int pixely)
    {
        return getTile(pixely * 128 + pixelX);
    }

    public tilemapStruct getTile(int index)
    {
        return p_tilemap[index];
    }

    //get/set scroll position by whole tile position
    public Point GridPos
    {
        get
        {
            int x = (int)p_scrollPos.X / p_tileSize;
            int y = (int)p_scrollPos.Y / p_tileSize;
            return new Point(x, y);
        }
        set
        {
            float x = value.X * p_tileSize;
            float y = value.Y * p_tileSize;
            p_scrollPos = new PointF(x, y);
        }
    }

    //get/set scroll position by pixel position
    public PointF ScrollPos
    {
        get { return p_scrollPos; }
        set { p_scrollPos = value; }
    }

    public bool loadTilemap(string filename)
    {
        try
        {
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
                data = element.GetElementsByTagName("tile")[0].InnerText;
                index = Convert.ToInt32(data);
                data = element.GetElementsByTagName("value")[0].InnerText;
                ts.tilenum = Convert.ToInt32(data);
                data = element.GetElementsByTagName("data1")[0].InnerText;
                ts.data1 = Convert.ToString(data);
                data = element.GetElementsByTagName("data2")[0].InnerText;
                ts.data2 = Convert.ToString(data);
                data = element.GetElementsByTagName("data3")[0].InnerText;
                ts.data3 = Convert.ToString(data);
                data = element.GetElementsByTagName("data4")[0].InnerText;
                ts.data4 = Convert.ToString(data);
                data = element.GetElementsByTagName("collidable")[0].InnerText;
                ts.collidable = Convert.ToBoolean(data);
                data = element.GetElementsByTagName("portal")[0].InnerText;
                ts.portal = Convert.ToBoolean(data);
                data = element.GetElementsByTagName("portalx")[0].InnerText;
                ts.portalx = Convert.ToInt32(data);
                data = element.GetElementsByTagName("portaly")[0].InnerText;
                ts.portaly = Convert.ToInt32(data);
                data = element.GetElementsByTagName("portalfile")[0].InnerText;
                ts.portalfile = Convert.ToString(data);

                //store data in tilemap
                p_tilemap[index] = ts;
            }
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
            return false;
        }
        return true;
    }

    public bool loadPalette(string filename, int columns)
    {
        p_columns = columns;
        try
        {
            p_bmpTiles = new Bitmap(filename);
        }
        catch (Exception ex)
        {
            return false;
        }
        return true;
    }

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

    public void Draw(Rectangle rect)
    {
        Draw(rect.X, rect.Y, rect.Width, rect.Height);
    }

    public void Draw(int width, int height)
    {
        Draw(0, 0, width, height);
    }

    public void Draw(int x, int y, int width, int height)
    {
        Rectangle source = new Rectangle((int)p_subtile.X,
            (int)p_subtile.Y, width, height);
        p_game.Device.DrawImage(p_bmpScrollBuffer, x, y, source,
            GraphicsUnit.Pixel);
    }
}
```

## 这是一个数据驱动的游戏世界

在上一章中，我们学习了如何创建树木精灵列表并在游戏世界中绘制它们，以便当玩家移动时，树木会出现在滚动视口内。当你想要散布随机环境物品（如灌木、房屋、咖啡店、软件商店，嗯，任何你想要的东西）时，这效果很好。我们也可以使用关卡编辑器将对象定位到特定位置，这比使用随机性更有用，尤其是当你需要指望某个东西在某个位置时。例如，你可能有一个任务，要求玩家找到某个地标，附近埋藏着宝藏。

数据字段编号为 1 到 4，可以包含任何类型的数据——数字或字符串。如果我们使用这些字段来定位物品，可以这样使用它们：

- 数据 1：物品编号
- 数据 2：位置 x
- 数据 3：位置 y
- 数据 4：脚本函数

物品编号将来自游戏物品数据库，或者可能是精灵的编号或 _名称_。物品的 x.y 位置在数据 2 和 3 中。第四个有点有趣。什么是脚本函数？这有点超出本书的范围，但如果我们想 _真正_ 让这个关卡编辑器和游戏引擎变得有趣，我们可以为游戏添加 Lua 脚本支持。Lua 是一种解释型编程语言——这意味着 Lua 源代码不会被编译；它只是存储在文本文件中并被视为文本，然而 Lua 解释器会在运行时 _运行_ 我们的脚本代码。对脚本的影响是巨大的。想象一下能够 _在不重启游戏的情况下_ 编辑脚本。是的，这是可能的：编辑脚本，保存它，然后使用 Lua 解释器加载并执行脚本。就像我说的，这有点复杂，但它为游戏增加了巨大的设计自由度，否则游戏将受限于其数据和引擎。我们将在下一节为游戏添加 Lua 脚本支持。

现在我们需要查看一些代码来使这一切正常工作。其中，我们现在需要在 `loadTilemap()` 函数中做一些工作，因为有了新字段。

### 创建传送门

传送门是通往另一个维度的门户。或者，就我们这里的编辑器而言，是地图上的一个新 x.y 位置。或者是另一个地图文件！让我们先从单个地图上的一系列传送门开始，然后看看如何传送到另一个世界。请查看图 9.1 中高亮显示的瓦片的数据。传送门标志已被选中，而 x 和 y 字段设置为坐标 (101,16)。这里的示例使用地面上的游戏世界表示，而不是地牢关卡，以便清晰——地牢关卡既更小又更难移动。

位置 (101,16) 在地图的右侧，如图 9.2 所示。我们想要做的是，当我们的角色走进传送门瓦片时，游戏跳转到该位置。附近，目标位置是另一个传送门瓦片。

