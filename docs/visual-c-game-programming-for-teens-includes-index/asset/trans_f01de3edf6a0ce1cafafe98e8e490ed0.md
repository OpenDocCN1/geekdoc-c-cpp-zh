

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_155_0.png)

图 7.1
关卡编辑器窗口可调整大小，以适应大型宽屏显示器。

地牢将是一段通向第 2 关的楼梯。图 7.1 显示了放大后的关卡编辑器，以便在编辑器窗口中显示更多第一关的内容。

但是，我们不必为每张地图都 *实际使用* 那么大的尺寸。通过使用 `collidable` 属性定义区域，我们可以将玩家的移动限制在被墙壁包围的较小区域内。虽然瓦片地图将保持固定为 128x128，但我们可以使用更小的区域，并通过传送门组合多个瓦片地图来创建更大的区域。游戏玩法的可能性是无穷无尽的！如果你打算创建包含小关卡的地牢爬行游戏，那么你可以在单个瓦片地图上放置四个或更多关卡。请注意图 7.2 中的微型示例地牢仅占据大约 25 个瓦片宽——瓦片地图最多可处理 128 个！这有点涉及设计领域，但我建议按关卡编号成比例地增加关卡大小。让玩家通过快速完成关卡来获得一些早期成功，并使更深层的地牢关卡更大、更危险！因此，随着玩家角色等级的提升，他或她将 *向下* 进入地牢的更深处。还要考虑地牢中游戏的时长。如果只有 20 个关卡，且玩家每个关卡能在五分钟或更短时间内完成，那么整个游戏大约在一个半小时内就能通关。决定你想给玩家多少游戏时长，并相应地设计关卡。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_156_0.png)

图 7.2 添加细节（例如墙角）可提高地牢关卡的真实感。

图 7.2 显示了第一个地牢关卡，墙壁上添加了一些角落瓦片以提高关卡的真实感。我建议你主要使用垂直和水平墙壁瓦片快速拼凑关卡设计，在基本布局按你想要的样子完成后，再添加这样的细节。

此外，还要注意玩家的等级。你希望他在角色只有 3 级或 4 级时就通关游戏吗？那将剥夺玩家使用高级技能的乐趣！请记住，这是一款角色扮演游戏，最重要的是让玩家在升级角色时获得乐趣。如果一切结束得太快，那么花时间创建角色对玩家来说将显得是极大的时间浪费。让玩家根据地牢的难度升级。如果有必要，回收关卡以增加地牢中的关卡总数。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_157_0.png)

图 7.3 为实心墙壁瓦片添加可碰撞属性。

放置好所有墙壁瓦片后，你可以为每个瓦片设置可碰撞属性。首先，单击瓦片地图关卡编辑器窗口左下角的编辑模式按钮。这将把编辑器切换到瓦片编辑模式。然后，勾选可碰撞复选框以启用所选瓦片的碰撞，如图 7.3 所示。现在，为了加快速度，空格键已设置为切换可碰撞属性，因此只需单击一个瓦片并按空格键即可快速浏览关卡。

我要再次强调，当使用带有传送门瓦片的关卡文件时（我们将在第 9 章中介绍），游戏世界确实没有限制。当进入传送门时，游戏会将玩家传送到新位置。通过使用传送门文件以及坐标，我们甚至可以完全加载一个新的关卡文件，并使用相同的技术将玩家定位在该新文件中的任何位置。此外，传送玩家将几乎是瞬时的。这意味着，你可以通过在一边创建一条传送门瓦片条来创建一个边缘无缝的巨大关卡，这样当玩家到达该边缘时，玩家会继续向同一方向行走，并被包裹回起点。另外，如果两个关卡文件都设计了无缝边缘，玩家将永远不知道他刚刚进入了一个新的关卡文件！这可以营造出比实际更大的游戏世界的印象（有点像《星际迷航》中的全息甲板）。

要快速为所有实心瓦片设置可碰撞属性，可以使用动作菜单，其中有一个名为“自动设置可碰撞”的选项。首先，在调色板中选择一个作为基础“地面”瓦片的瓦片，执行操作时将跳过该瓦片。然后，在动作菜单中选择“自动设置可碰撞”项。这将使除所选瓦片外的每个瓦片都设置可碰撞属性！真是个省时的好方法！

## 加载和绘制关卡文件

我们在上一章中开发的自定义关卡编辑器生成包含游戏关卡信息的 XML 文件。我们可以加载 XML 文件

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_158_0.png)

图 7.4 使用“自动设置可碰撞”操作。

使用 System.Xml 命名空间中的 .NET 类——因此加载不是问题。渲染关卡是我们将重点关注的地方。首先，让我们只看看从关卡文件加载数据，并用它渲染一屏瓦片作为起点。到目前为止，我们只在编辑器中看到过游戏关卡，但现在我们将能够使用 C# 代码渲染关卡。要渲染关卡，我们需要两样东西：1) .xml 文件中的瓦片地图数据；以及 2) 存储在位图文件中的源瓦片。关卡文件描述了游戏关卡中每个位置应表示的瓦片编号。

以下是关卡查看器的源代码。此示例不知道如何滚动，但这是一个不错的起点。图 7.5 显示了我们第一次尝试渲染游戏关卡的结果。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_159_0.png)

图 7.5 关卡查看器演示仅显示游戏世界的左上角。

```
using System;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using System.Xml;

namespace Level_Viewer
{
    public partial class Form1 : Form
    {
        public struct tilemapStruct
        {
            public int tilenum;
            public string data1;
            public bool collidable;
        }

        const int COLUMNS = 5;
        private Bitmap bmpTiles;
        private Bitmap bmpSurface;
        private PictureBox pbSurface;
        private Graphics gfxSurface;
        private Font fontArial;
        private tilemapStruct[] tilemap;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Level Viewer";
            this.Size = new Size(800 + 16, 600 + 38);

            //create tilemap
            tilemap = new tilemapStruct[128 * 128];

            //Set up level drawing surface
            bmpSurface = new Bitmap(800, 600);
            pbSurface = new PictureBox();
            pbSurface.Parent = this;
        }
    }
}
```

```
pbSurface.BackColor = Color.Black;
pbSurface.Dock = DockStyle.Fill;
pbSurface.Image = bmpSurface;
gfxSurface = Graphics.FromImage(bmpSurface);

//create font
fontArial = new Font("Arial Narrow", 8);

//load tiles bitmap
bmpTiles = new Bitmap("palette.bmp");

//load the tilemap
loadTilemapFile("level1.level");
drawTilemap();
}

private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    bmpSurface.Dispose();
    pbSurface.Dispose();
    gfxSurface.Dispose();
}

private void loadTilemapFile(string filename)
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
            int value = 0;
            string data1 = "";
            bool collidable = false;

            //read tile index #
```

