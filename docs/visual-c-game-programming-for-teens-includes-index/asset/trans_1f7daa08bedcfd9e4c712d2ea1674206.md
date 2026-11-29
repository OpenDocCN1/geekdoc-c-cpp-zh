

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_232_0.png)

### 图 9.1 使用门户数据字段创建门户。

如果你在想为什么两个门户没有直接连接在一起，如果你愿意，可以自行尝试，但如果你将一个门户指向包含 *另一个* 门户的方块，那么你的角色将传送两次。除非你想要这种行为，就不要直接连接门户方块——让一个门户将玩家传送到附近，但不要直接传送到另一个门户上。或者，大胆去做，亲自看看会发生什么！在我们的示例中，你必须按 Space 键来触发门户，但如果你使用自动传送，那么玩家可能会被反复传送，甚至可能陷入门户循环。

## 传送到另一个维度

要让门户正常工作，我们首先需要做的是隔离角色精灵实际上位于“地面”的部分，可以说是这样。默认情况下，玩家精灵（在我们的代码中称为 *hero*）位于屏幕的左上角。由于精灵的大小为 96x96 像素，而 32x32 的方块要小得多，精灵占据了大量区域。如果我们使用左上角，那么玩家将从头部上方和左侧的位置与地面上的方块进行交互！这肯定行不通。因此，我们需要调整用于确定玩家行走方块的位置——我们需要隔离玩家的脚部。图 9.3 显示了玩家精灵的碰撞框。蓝色框表示整个角色的碰撞框，而小红色框（和红点）表示行走碰撞框。

小红色碰撞框及其中心的红点，才是我们实际想要用作中心点来确定精灵“行走于”哪个方块的内容。因此，当玩家走到门户方块上时，将准确地看起来像是精灵的脚在传送发生前触碰到了方块。Portal 演示程序将该坐标视为相对于滚动位置的位置，然后检索该位置方块的数据。图 9.4 显示了玩家所站立的门户方块的信息——请注意窗口左上角的消息。

在游戏中，门户的工作方式由你决定。你可以让它们在玩家仅仅踩到方块时自动传送玩家，也可以要求玩家执行某些操作——例如使用物品来触发门户。在我们的程序中，Space 键是触发器。当门户被激活时，玩家将被传送到目标坐标 (101,16)，如图 9.5 所示。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_233_0.png)

### 图 9.2 地图上第一个门户的目标位置是 (103,16)。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_234_0.png)

### 图 9.3 隔离玩家精灵与地面的“脚”部接触。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_234_1.png)

### 图 9.4 检测玩家何时踩到门户方块。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_235_0.png)

### 图 9.5 门户已将玩家传送到地图的另一端！

## 技巧

> 对每个示例中相同的旧地面方块感到厌倦了吗？替换掉它们！我们鼓励你使用不同的一组地面方块，或向此集合添加新方块。我仅使用这些相同的方块是为了保持一致性。你可以在关卡编辑器和游戏中替换方块。唯一的要求是你的方块调色板图像的方向应与书中展示的一致，并且方块保持 32x32 像素的大小。否则，将需要进行一些代码更改。

## 查找方块碰撞

Portal 演示程序还会在方块中查找 `Collidable` 属性，并在识别出可碰撞方块时在屏幕上报告。图 9.6 显示了当玩家走过可碰撞方块时打印的消息。虽然在本示例中精灵尚未响应可碰撞方块，但我们可以利用此信息在游戏的下一个主要版本中启用碰撞响应。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_236_0.png)

### 图 9.6 检测可碰撞方块。

## 提示

> 这个快速示例尚未完全打磨，因此你可能会看到一些抖动的精灵和时序问题。重点是先让这些功能运行起来，之后再让它们运行得更出色！

## 秘密门

有了门户系统，我们现在可以利用它来创建秘密门，让玩家看起来能穿墙而过！门户只是一个方块属性，用于定义玩家被移动到的目标位置。如果你将门户的目标设置为仅一两个方块远的方块，那么看起来就像玩家正在跳过障碍物。你可以使用此技巧越过实心物体或墙壁，如果需要触发物体或钥匙，效果会更好。

## 门户演示程序

以下是门户演示程序的源代码。

```
using System;
using System.Collections.Generic;
using System.Threading;
using System.Data;
using System.Drawing;
using System.Windows.Forms;
using RPG;

namespace Portal_Project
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
        bool gameover = false;
        Sprite hero;
        int heroDir = 0;
        bool portalFlag = false;
        Point portalTarget;
        int drawLast = 0;

        public Form1()
        {
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Portal Demo";

            //create game object
            Form form = (Form)this;
            game = new Game(ref form, 800, 600);

            //create tilemap
            level = new Level(ref game, 25, 19, 32);
            level.loadTilemap("portals.level");
            level.loadPalette("palette.bmp", 5);

            //load hero
            hero = new Sprite(ref game);
            hero.Image = game.LoadBitmap("hero_sword_walk.png");
            hero.Columns = 9;
            hero.TotalFrames = 9 * 8;
            hero.Size = new Size(96, 96);
            hero.Position = new Point(400 - 48, 300 - 48);
            hero.AnimateWrapMode = Sprite.AnimateWrap.WRAP;
            hero.AnimationRate = 20;

            while (!gameover)
            {
                doUpdate();
            }
            Application.Exit();
        }

        private void Form1_KeyUp(object sender, KeyEventArgs e)
        {
            switch (e.KeyCode)
            {
                case Keys.Escape:
                    gameover = true;
                    break;
                case Keys.Up:
                case Keys.W:
                    keyState.up = false;
                    break;
                case Keys.Down:
                case Keys.S:
                    keyState.down = false;
                    break;
                case Keys.Left:
                case Keys.A:
                    keyState.left = false;
                    break;
                case Keys.Right:
                case Keys.D:
                    keyState.right = false;
                    break;
                case Keys.Space:
                    if (portalFlag)
                        level.GridPos = portalTarget;
                    break;
            }
        }

        private void Form1_KeyDown(object sender, KeyEventArgs e)
        {
            switch (e.KeyCode)
            {
                case Keys.Up:
                case Keys.W:
                    keyState.up = true;
                    break;
                case Keys.Down:
                case Keys.S:
                    keyState.down = true;
                    break;
                case Keys.Left:
                case Keys.A:
                    keyState.left = true;
                    break;
                case Keys.Right:
                case Keys.D:
                    keyState.right = true;
                    break;
            }
        }

        private void doUpdate()
        {
            //move the tilemap scroll position
            int steps = 8;
            PointF pos = level.ScrollPos;
            //up key movement
            if (keyState.up)
            {
                if (hero.Y > 300 - 48)
                    hero.Y -= steps;
                else
                {
                    pos.Y -= steps;
                    if (pos.Y < 0)
                        hero.Y -= steps;
                }
            }
            //down key movement
            else if (keyState.down)
            {
                if (hero.Y < 300 - 48)
                    hero.Y += steps;
                else
                {
                    pos.Y += steps;
                    if (pos.Y >= (127 - 19) * 32)
                        hero.Y += steps;
                }
            }

            //left key movement
            if (keyState.left)
            {
                if (hero.X > 400 - 48)
                    hero.X -= steps;
                else
                {
                    pos.X -= steps;
                    if (pos.X <= 0)
                        hero.X -= steps;
                }
            }
            //right key movement
            else if (keyState.right)
            {
                if (hero.X < 400 - 48)
                    hero.X += steps;
                else
                {
                    pos.X += steps;
                    if (pos.X >= (127 - 25) * 32)
                        hero.X += steps;
                }
            }

            //update scrolller position
            level.ScrollPos = pos;
            level.Update();

            //limit player sprite to the screen boundary
            if (hero.X < 32)
                hero.X = 32;
            else if (hero.X > 800 - 65)
                hero.X = 800 - 65;
            if (hero.Y < -48)
                hero.Y = -48;
        }
    }
}

