

## 键盘事件

在多媒体应用程序中，尤其是游戏中，你通常需要移动对象。这种移动可以是自动的（使用 Timer 控件）以实现动画效果。但有时你希望用户能够移动对象。一种可能性（本章前面已学习）是使用鼠标和相应的鼠标事件。在这里，我们考虑一种替代的移动技术：键盘事件。我们将学习如何检测按键和释放按键。这些事件可以用于在应用程序中触发所需的效果（例如对象移动）。

在使用文本框控件的应用程序中，我们已经见过一个键盘事件，即 KeyPress 事件。在该事件中，我们可以检查用户的按键，并确定它们在当前控件的上下文中是否可接受。KeyPress 事件对于检测具有 ASCII 表示的键很有用。它无法检测没有此类表示的键。没有 ASCII 值的键示例包括 Alt、Ctrl、Shift、光标控制键和其他控制键。要检测按下此类键（以及 ASCII 键）和此类键的组合，我们使用 KeyDown 事件方法。该方法的形式是：

```
private void controlName_KeyDown(object sender, KeyEventArgs e) {
}
```

参数如下：

| sender | 按下键以调用方法时处于活动状态的控件 |
|---|---|
| e | 事件处理程序，揭示按下了哪个键以及按下键时某些控制键的状态 |

我们关心事件处理程序 e 的几个属性：

| e.Alt | 指示是否按下 Alt 键的布尔属性 |
|---|---|
| e.Control | 指示是否按下 Ctrl 键的布尔属性 |
| e.KeyCode | 给出按下的键的键码 |
| e.Shift | 指示是否按下任一 Shift 键的布尔属性 |

KeyCode 属性是 Keys 类的成员。每个可按下的键都有对应的值（请参阅联机帮助）。Visual C# IDE 的 IntelliSense 功能会在需要时提供 KeyCode 值（只需键入 Keys 后跟一个点，将出现一个选项列表）。KeyDown 事件通常具有 switch 结构，为每个预期的可能键（或键组合）提供一个 case 子句。

你可能还想检测先前按下的键的释放。这可以通过 KeyUp 事件来完成。该方法的大纲是：

```
private void controlName_KeyUp(object sender, KeyEventArgs e) {
}
```

参数如下：

| sender | 释放键以调用方法时处于活动状态的控件 |
|---|---|
| e | 事件处理程序，揭示释放了哪个键以及释放键时某些控制键的状态 |

我们关心事件处理程序 e 的几个属性：

| e.Alt | 指示是否按下 Alt 键的布尔属性 |
|---|---|
| e.Control | 指示是否按下 Ctrl 键的布尔属性 |
| e.KeyCode | 给出释放的键的键码 |
| e.Shift | 指示是否按下任一 Shift 键的布尔属性 |

KeyCode 属性的用法与 KeyDown 事件中相同。

在使用 KeyDown 或 KeyUp 方法移动对象时，建议将窗体的 KeyPreview 属性设置为 True。在这种情况下，窗体将接收所有 KeyPress、KeyDown 和 KeyUp 事件。在窗体的事件处理程序完成按键处理后，按键将分配给具有焦点的控件。若要仅在窗体级别处理键盘事件而不允许控件接收键盘事件，请将窗体的 KeyPress 或 KeyDown 事件中的 e.Handled 参数设置为 true。

## 示例 9-10

### 精灵动画

- 1. 在本应用程序中，我们将向在示例 9-9 中实现的滚动背景添加一条游动的鱼。并且，我们使用光标控制键上下移动鱼。我们只需对代码进行几处更改。打开示例 9-9。

- 2. 在 LearnVCS\VCS Code\Class 9\Example 9-10 文件夹中有一个名为 fish.bmp 的图形文件。这就是鱼的图形。将此文件复制到应用程序的 Bin\Debug 文件夹中（你可能需要先创建该文件夹）。

- 3. 将 frmScroll 的 KeyPreview 属性设置为 True。

- 4. 在代码窗口顶部的其他 using 语句中添加此行：using System.Drawing.Imaging;

- 5. 将这些“鱼”变量添加到窗体级别声明中：Image fish;

```
ImageAttributes fishAttributes = new ImageAttributes();
int fishX, fishY;
```

- 6. 将着色代码添加到 frmScroll Load 方法中以初始化“鱼”变量：private void frmScroll_Load(object sender, EventArgs e)

```
{
    background = Image.FromFile(Application.StartupPath + "\\undrsea1.bmp"); // make sure viewer is same height as background image
    pnlViewer.Height = background.Height;
    viewer = pnlViewer.CreateGraphics();
    fishAttributes.SetColorKey(Color.FromArgb(192, 192, 192), Color.FromArgb(192, 192, 192));
    fish = Image.FromFile(Application.StartupPath + "\\fish.bmp"); // draw fish in middle of viewer
    fishX = (int)(0.5 * (pnlViewer.ClientSize.Width - fish.Width));
    fishY = (int)(0.5 * (pnlViewer.ClientSize.Height - fish.Height));
}
```

- 7. 将着色代码添加到 timScroll Tick 方法中以在背景上绘制鱼：private void timScroll_Tick(object sender, EventArgs e)

```
{
    int addedWidth;
    Rectangle rectangleDest, rectangleSrc;
    // Find next location on background
    scrollX += hsbScroll.Value;
    if (scrollX > background.Width)
    {
        scrollX = 0;
    }
    // When x is near right edge, we need to copy
    // two segments of the background into viewer
    if (scrollX > (background.Width - pnlViewer.ClientSize.Width)) {
        addedWidth = background.Width - scrollX;
        rectangleDest = new Rectangle(0, 0, addedWidth, pnlViewer.ClientSize.Height);
        rectangleSrc = new Rectangle(scrollX, 0, addedWidth, background.Height);
        viewer.DrawImage(background, rectangleDest, rectangleSrc, GraphicsUnit.Pixel);
        rectangleDest = new Rectangle(addedWidth, 0, pnlViewer.ClientSize.Width - addedWidth, background.Height);
        rectangleSrc = new Rectangle(0, 0, pnlViewer.ClientSize.Width - addedWidth, background.Height);
        viewer.DrawImage(background, rectangleDest, rectangleSrc, GraphicsUnit.Pixel);
    }
    else {
        rectangleDest = new Rectangle(0, 0, pnlViewer.ClientSize.Width, pnlViewer.ClientSize.Height);
        rectangleSrc = new Rectangle(scrollX, 0, pnlViewer.ClientSize.Width, background.Height);
        viewer.DrawImage(background, rectangleDest, rectangleSrc, GraphicsUnit.Pixel);
    }
}

// draw fish
Rectangle fishDest = new Rectangle(fishX, fishY, fish.Width, fish.Height);
viewer.DrawImage(fish, fishDest, 0, 0, fish.Width, fish.Height, GraphicsUnit.Pixel,
fishAttributes);
```

- 8. 在 frmScroll KeyDown 方法中使用此代码（新代码）：private void frmScroll_KeyDown(object sender, KeyEventArgs e) {

```
if (e.KeyCode == Keys.Up)
{
    fishY -= 5;
}
else if (e.KeyCode == Keys.Down)
{
    fishY += 5;
}
e.Handled = true;
}
```

这将使鱼向上移动（向上光标键）和向下移动（向下光标键）。

- 9. 运行应用程序并保存它（保存在 LearnVCS/VCS Code/Class 9 文件夹中的示例 9-10 文件夹中）。使用向上光标键上移鱼，使用向下光标键下移鱼。请注意，无论鱼在哪里，背景都会显示出来。以下是鱼在水中间的位置：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1024_0.png)

以下是鱼在岩石旁的位置：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1024_1.png)

以下是一条神奇的飞鱼：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1024_2.png)

你现在知道了在视频游戏中制作动画的秘诀——滚动背景和精灵的使用。

## 碰撞检测

当对象在多媒体演示或视频游戏中移动时，我们需要一种方法来查看两个项目是否碰撞或重叠。例如，在篮球游戏中，你需要查看球是否进入篮筐。在纸牌接龙游戏中，你需要查看一张卡片是否正确地放在另一张卡片上。在文件处置应用程序中，你想知道文件何时到达垃圾桶。矩形区域描述了多媒体应用程序中所有移动的对象。因此，我们想知道两个矩形是否相交。在 Visual C# 中，可以使用我们之前见过的 **Rectangle** 结构的 **IntersectsWith** 方法来完成此测试。

要使用 IntersectsWith 方法，我们需要两个 **Rectangle** 结构。如果 **rectangle1** 和 **rectangle2** 描述的是正在检查相交的矩形，则此表达式：

```
rectangle1.IntersectsWith(rectangle2)
```

将返回两个布尔值之一。如果 rectangle1 和 rectangle2 相交，则返回 **真**。如果 rectangle1 和 rectangle2 之间没有相交，则返回 **假**。

仅仅因为两个矩形相交，你可能不想声明发生碰撞。还有其他方法（请参阅 **Intersect** 方法），它们不仅能确定是否存在相交，还能确定两个矩形之间重叠区域的大小。使用这些替代方法，你可以检测相交，并在检测后查看相交区域有多大。如果此相交区域相对于所比较矩形的大小较小，你可能不允许发生碰撞。或者，你可能希望根据相交区域的位置做出不同的响应。例如，如果球击中（与之碰撞）球拍的一侧，球将朝一个方向运动。如果球击中球拍的另一侧，则假设不同的反弹方向。

