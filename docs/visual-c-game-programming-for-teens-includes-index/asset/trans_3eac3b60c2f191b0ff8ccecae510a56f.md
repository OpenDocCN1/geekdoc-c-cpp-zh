

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_209_0.png)

图 8.2 树木精灵图表包含 32 棵可用于场景的独特树木和灌木。感谢 Reiner Prokein 提供。

好吧——虽然用木箱和木桶填满有墙的地牢关卡可能很有趣（这些是典型地牢爬行类游戏类型的常见元素！）。

图 8.3 显示了“随机树木”演示程序正在运行。请注意帧率数值！如以下源代码清单所示，树木仅在前 1000 像素范围内随机放置，包括水平和垂直方向。请随意尝试代码，如果需要，可以将树木范围扩展到整个关卡。只需注意所添加对象的数量。虽然只绘制可见的树木精灵，但每帧都会检查整个列表，如果对象太多，这会显著减慢程序运行速度。为什么不做个小实验呢？看看在帧率降低到无法游玩之前，你能添加多少棵树？

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_210_0.png)

**图 8.3**
随机树木已添加到游戏世界中。

此示例需要在 Game 类中添加一个名为 Random 的新函数，因此让我们先来看看它：

```csharp
public int Random(int max)
{
    return Random(0, max);
}

public int Random(int min, int max)
{
    return p_random.Next(min, max);
}

using System;
using System.Threading;
using System.Collections.Generic;
```

```csharp
using System.Drawing;
using System.Windows;
using System.Windows.Forms;
using System.Xml;

namespace RPG
{
    public partial class Form1 : Form
    {
        public struct keyStates
        {
            public bool up, down, left, right;
        }

        Game game;
        Level level;
        keyStates keyState;
        bool gameover;
        Bitmap treeImage;
        List<Sprite> trees;
        int treesVisible;
        int drawLast;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_FormClosed(object sender, FormClosedEventArgs e)
        {
            gameover = true;
        }
        private void Form1_Load(object sender, EventArgs e)
        {
            gameover = false;
            treesVisible = 0;
            drawLast = 0;
            this.Text = "Random Tree Demo";

            //create game object
        }
    }
}
```

```csharp
Form form = (Form)this;
game = new Game(ref form, 800, 600);

//create tilemap
level = new Level(ref game, 25, 19, 32);
level.loadTilemap("sample.level");
level.loadPalette("palette.bmp", 5);

//load trees
treeImage = game.LoadBitmap("trees64.png");
trees = new List<Sprite>();
for (int n = 0; n < 100; n++)
{
    Sprite tree = new Sprite(ref game);
    tree.Image = treeImage;
    tree.Columns = 4;
    tree.TotalFrames = 32;
    tree.CurrentFrame = game.Random(31);
    tree.Size = new Size(64, 64);
    tree.Position = new PointF(game.Random(1000), game.Random(1000));
    trees.Add(tree);
}

while (!gameover)
{
    doUpdate();
}
Application.Exit();

private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
    case Keys.Escape: gameover = true; break;
    case Keys.Up:
    case Keys.W: keyState.up = true; break;
    case Keys.Down:
    case Keys.S: keyState.down = true; break;
    case Keys.Left:
    case Keys.A: keyState.left = true; break;
    case Keys.Right:
    case Keys.D: keyState.right = true; break;
    }
}
```

```csharp
private void Form1_KeyUp(object sender, KeyEventArgs e)
{
    switch (e.KeyCode)
    {
    case Keys.Up:
    case Keys.W: keyState.up = false; break;
    case Keys.Down:
    case Keys.S: keyState.down = false; break;
    case Keys.Left:
    case Keys.A: keyState.left = false; break;
    case Keys.Right:
    case Keys.D: keyState.right = false; break;
    }
}
```

```csharp
private void drawTrees()
{
    int sx, sy;
    treesVisible = 0;
    foreach (Sprite tree in trees)
    {
        sx = (int)level.ScrollPos.X;
        sy = (int)level.ScrollPos.Y;
        if (tree.X > sx && tree.X < sx + 24 * 32 && tree.Y > sy && tree.Y < sy + 18 * 32)
        {
            int rx = Math.Abs(sx - (int)tree.X);
            int ry = Math.Abs(sy - (int)tree.Y);
            tree.Draw(rx, ry);
            treesVisible += 1;
        }
    }
}
```

```csharp
private void doUpdate()
{
    //respond to user input
    int steps = 4;
    PointF pos = level.ScrollPos;
    if (keyState.up) pos.Y -= steps;
    if (keyState.down) pos.Y += steps;
    if (keyState.left) pos.X -= steps;
    if (keyState.right) pos.X += steps;
    level.ScrollPos = pos;

    //refresh level renderer
    level.Update();

    //get the untimed core frame rate
    int frameRate = game.FrameRate();

    //drawing code should be limited to 60 fps
    int ticks = Environment.TickCount;
    if (ticks > drawLast + 16)
    {
        drawLast = ticks;

        //draw the tilemap
        level.Draw(0, 0, 800, 600);

        //draw the trees in view
        drawTrees();

        //print the stats
        game.Print(0, 0, "Scroll " + level.ScrollPos.ToString());
        game.Print(250, 0, "Frame rate " + frameRate.ToString());
        game.Print(500, 0, "Visible trees " + treesVisible.ToString() + "/" + 100);

        //refresh window
        game.Update();
        Application.DoEvents();
    }
    else
    {
        //throttle the cpu
        Thread.Sleep(1);
    }
}
}
```

## 添加动画角色

随机树物很有趣，但一个没有任何角色的滚动游戏世界已经不那么迷人了。我们目前对这个话题稍微超前了一些，该话题将在第 III 部分“探索地牢”中介绍，该部分从第 10 章“创建角色和怪物”开始。但是，我们确实需要一个动画角色来在游戏世界中走动，并开始与之交互。图 8.4 显示了用于角色的精灵图表。

每个动画集有九帧，共有八个方向，总共 72 帧动画。由于对角方向需要两个按键（例如上和左），因此先处理对角方向，然后用 Else 语句处理四个基数方向。此演示的核心代码再次位于 doUpdate() 函数中，与之前的演示一样。首先，我们绘制关卡，这也起到了擦除窗口的作用，节省了通常用于清除屏幕所需的处理器周期。接下来，如果树木位于关卡的当前滚动区域内，则绘制树木。最后，绘制英雄角色精灵。此演示中没有精灵 Z 缓冲——也就是说，没有某些精灵优先于其他精灵绘制的优先级，这一点在功能齐全的游戏中需要解决。图 8.5 显示了“四处走动”演示的运行效果。

## 夸张的尺寸

> 游戏中的角色明显与环境不成比例。在某些情况下，玩家比一棵全尺寸的树还要高！在这类游戏中这很常见，通过某种方式突出显示来吸引屏幕上重要物品的注意。角色必须比周围环境稍大一些，才能看得见！如果游戏屏幕按比例渲染所有对象，那么与树相比，角色只有几像素高。游戏屏幕是现实世界的一种表现——或者，至少是某个其他世界的表现。

关于本章中的树木美术：树木只是你希望在游戏世界中拥有的任何环境对象的表现形式。只需更改图像，绘制房屋、标志、岩石、墙壁或任何你能想象的东西！把树木看作任何对象的占位符！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_216_0.png)

**图 8.4**
此精灵图表用于演示中的动画行走角色。

由于此程序与之前的程序非常相似，此处仅显示重要代码，而非完整清单。有关完整的“四处走动”演示，请参阅本章的资源。

```csharp
using System;
using System.Threading;
using System.Collections.Generic;
using System.Drawing;
using System.Windows;
```

