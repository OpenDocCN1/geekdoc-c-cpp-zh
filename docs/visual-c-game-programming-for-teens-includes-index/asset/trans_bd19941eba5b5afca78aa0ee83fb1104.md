

## 第 4 章

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_95_0.png)

## 碰撞检测

得益于过去两章开发的代码，我们可以在屏幕上绘制和制作精灵动画。在本章中，我们将通过赋予它们相互碰撞的能力，使它们更加栩栩如生。这是使用一种称为 *碰撞检测* 的技术完成的。当两个精灵接触或重叠时，就会发生碰撞。为了演示这一新概念，我们将创建一个名为 Archery Game 的简单项目。碰撞是比您迄今所学的先前主题更高级的技术，那些主题更多地专注于仅仅将东西显示在屏幕上。这是测试碰撞的一种非常直接的方法。另一种技术，最终用于地下城爬行者，是计算两个精灵之间的距离。让我们从本章中较简单的方法开始，距离方法将在后面的游戏章节中介绍。

本章将涵盖以下内容：

- 对实体物体做出反应
- 矩形相交
- 碰撞测试
- 射箭游戏（碰撞演示）

### 对实体物体做出反应

碰撞检测是一项您应该学习的重要技术。它是每款已制作游戏的要求。我想不出有任何游戏不需要碰撞检测，因为它是游戏玩法中如此基本的方面。如果没有碰撞，游戏中就没有动作、目标或目的。如果没有发生碰撞，就无法与游戏进行交互。换句话说，碰撞检测使游戏中的精灵栩栩如生，并使游戏可信。碰撞检测发生的每种情况不一定意味着某物被击中或摧毁。我们还可以使用碰撞测试来防止玩家进入某些区域（例如无法通过的湖泊或山区）。

### 矩形相交

使用 System.Drawing.Rectangle 类可以很容易地进行碰撞检测。首先，您将基于一个对象（例如精灵）的位置和大小创建一个矩形。然后，您需要为第二个对象创建一个类似的矩形。一旦您有了两个矩形，它们表示两个对象的位置和大小，您就可以测试矩形是否相交。我们可以使用 Rectangle 类中名为 IntersectsWith() 的函数来完成此操作。图 4.1 展示了边界矩形

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_96_0.png)

图 4.1 精灵的尺寸定义其边界矩形。

示例程序中两个精灵的边界矩形。在大多数情况下，图像本身被用作边界矩形，其中包括通常围绕图像的透明像素。

### 碰撞测试

在上一章中，我们学习了使用 Sprite 类进行精灵编程，添加了一个名为 IsColliding 的方法——但没有立即使用它，因为它是为本章的需求预先创建的！以下是 IsColliding() 函数：

```
public bool IsColliding(ref Sprite other)
{
    //test for bounding rectangle collision
    bool collision = Bounds.IntersectsWith(other.Bounds);
    return collision;
}
```

### 提示

> 如果确保精灵图像边缘周围几乎没有空白空间，您的游戏效果会更好，因为图像被用作边界矩形！

让我们剖析此方法以确定其功能。首先，请注意 IsColliding 返回一个 bool 值（真或假）。另请注意，只有一个通过引用（ref）传递的 Sprite。因此，内存中的整个精灵对象（包含其所有属性和方法）不会作为参数复制，只传递对精灵的引用。该方法之所以简洁，部分归功于 Sprite.Bounds 属性，该属性返回一个表示精灵在屏幕上显示的位置和大小的 Rectangle。因此，本质上根据每个精灵的位置和大小创建了两个矩形，然后使用 IntersectsWith() 来查看它们是否相互重叠。图 4.2 展示了两个精灵之间发生碰撞的示意图。

### 定义

> “碰撞”是一个误称，因为在游戏中除非我们编写代码使其发生，否则实际上没有任何东西会碰撞。精灵不会自动相互碰撞。这也是我们作为游戏程序员必须处理的另一件事！

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_98_0.png)

图 4.2 两个边界矩形已相交。

通常，执行碰撞测试的代码相对于我们需要编写以响应碰撞事件的代码来说是微不足道的！

### 射箭游戏（碰撞演示）

为了使用我们的新代码演示精灵碰撞测试，我根据本书的总体主题快速制作了一个演示，如图 4.3 所示。让我向您展示如何创建此项目。我们将重复使用先前编写的类来简化游戏并减少否则所需的代码量。此新游戏完全在图形模式下进行，具有真实的碰撞检测。

### Sprite 类

将上一章的 Sprite 演示项目中的 Sprite.cs 文件复制到新项目中，这样我们就不必在本章中再次列出源代码！自上一章以来，Sprite 类未做任何更改！

### Game 类

我们无需在此处再次列出 Game.cs 的源代码，因为它自上一章以来也没有更改——只需将上一个项目中的文件复制到本章的新项目中即可。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_99_0.png)

图 4.3 碰撞演示程序演示了边界矩形碰撞测试。

### Form1 类

游戏循环和游戏玩法代码都位于 Form 源代码文件 Form1.cs 中。创建新项目时，Form1 会自动添加，因此您可以打开其源代码并输入此代码。将 Game.cs 和 Sprite.cs 添加到项目，获取位图文件，并观察其运行。特定于碰撞的代码以粗体突出显示。

```
using System;
using System.Drawing;
using System.Windows.Forms;
using RPG;

namespace Collision_Demo
{
    public partial class Form1 : Form
    {
        Game game;
        bool p_gameOver = false;
        int p_startTime = 0;
        int p_currentTime = 0;
        int frameCount = 0;
        int frameTimer = 0;
        float frameRate = 0;
        int score = 0;
        Sprite dragon;
        Sprite zombie;
        Sprite spider;
        Sprite skeleton;
        Bitmap grass;
        Sprite archer;
        Sprite arrow;
```

```
public Form1()
{
    InitializeComponent();
}
```

```
private void Form1_Load(object sender, EventArgs e)
{
    Main();
}
```

```
private void Form1_KeyDown(object sender, KeyEventArgs e)
{
    Game_KeyPressed(e.KeyCode);
}
```

```
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    Shutdown();
}
```

```
public bool Game_Init()
{
    this.Text = "Archery Shooting Game";

    //load the grassy background
    grass = game.LoadBitmap("grass.bmp");
//load the archer
archer = new Sprite(ref game);
archer.Image = game.LoadBitmap("archer_attack.png");
archer.Size = new Size(96, 96);
archer.Columns = 10;
archer.TotalFrames = 80;
archer.AnimationRate = 20;
archer.Position = new PointF(360, 500);
archer.AnimateDirection = Sprite.AnimateDir.NONE;
```

```
//load the arrow
arrow = new Sprite(ref game);
arrow.Image = game.LoadBitmap("arrow.png");
arrow.Size = new Size(32, 32);
arrow.TotalFrames = 1;
arrow.Velocity = new PointF(0, -12.0f);
arrow.Alive = false;
```

```
//load the zombie
zombie = new Sprite(ref game);
zombie.Image = game.LoadBitmap("zombie_walk.png");
zombie.Size = new Size(96, 96);
zombie.Columns = 8;
zombie.TotalFrames = 64;
zombie.Position = new PointF(100, 10);
zombie.Velocity = new PointF(-2.0f, 0);
zombie.AnimationRate = 10;
```

```
//load the spider
spider = new Sprite(ref game);
spider.Image = game.LoadBitmap("redspiderwalking.png");
spider.Size = new Size(96, 96);
spider.Columns = 8;
spider.TotalFrames = 64;
spider.Position = new PointF(500, 80);
spider.Velocity = new PointF(3.0f, 0);
spider.AnimationRate = 20;
```

```
//load the dragon
dragon = new Sprite(ref game);
```

