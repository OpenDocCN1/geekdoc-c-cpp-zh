

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_135_0.png)

图 6.13 测试“填充空白瓦片”操作项。

## 清除数据字段

动作菜单中的接下来两个选项，清除所有数据和清除所有可碰撞项，作用于关卡中瓦片的数据字段。正如它们的标题所暗示的，这些选项会清除每个瓦片的数据字段或可碰撞字段。这里缺少的是可以独立于其他字段清除传送门字段的类似操作。毫无疑问，从设计师的角度来看，我们可以利用这个菜单做很多很棒的事情来改进关卡编辑器！

## 构建编辑器

关卡编辑器的 GUI 有点复杂。一方面，它是使用分割面板（System.Windows.Forms.SplitContainer）、普通面板（System.Windows.Forms.Panel）以及若干图片框（PictureBox）、菜单（System.Windows.Forms.MenuStrip）和大量滚动条创建的。总而言之，要在这里从零开始解释如何创建 GUI，

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_136_0.png)

图 6.14
所有空白瓦片都已填充为草地瓦片。

需要大量的说明。所以，我建议你打开本章资源文件中包含的项目来查看窗体。我们将介绍编辑器的源代码，让你了解它的工作原理——源代码就像粘合剂，使窗体控件协同工作。

## 瓦片调色板的重要性

让我们来看看瓦片调色板，它可以说是编辑器中最重要的部分（参考图 6.10 查看瓦片）。目前，瓦片调色板固定使用了游戏中此时所需的瓦片，但由于调色板是一个带有关联 Graphics 和 Bitmap 对象的 PictureBox，我们可以根据需要对其进行修改——添加瓦片、删除瓦片等等。瓦片固定为 32x32 像素——这是编辑的不错尺寸，尤其是在处理巨大的游戏关卡时。我们没有理由不能使用不同的瓦片尺寸，因为源代码可以将 32x32 或 64x64 或任何其他合理尺寸作为变量来处理，就像使用硬编码的数字对一样。由于看起来有 3D 效果的墙壁瓦片（我们可能称之为“2.5D”瓦片）比角色美术资源小得多，我们很可能需要在游戏中使用比编辑器中更大的瓦片尺寸 *在游戏中*。（下一章将介绍角色。）

我就假设你已经打开了项目，我们将在介绍编辑器工作原理的同时过一遍源代码。图 6.15 显示了 Visual Studio 窗体设计器中的编辑器。

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_137_0.png)

图 6.15 Visual Studio 窗体设计器中的编辑器 GUI。

左侧是瓦片调色板。这是用于创建游戏关卡的源瓦片集合，每个瓦片的大小为 32x32 像素。调色板中每个瓦片之间还有一个一像素的边框分隔。如果你创建自己的调色板或向此调色板添加内容，请务必保持每个瓦片之间的一像素边框，因为编辑器（和游戏！）依赖该空间存在才能正确工作。如果你想替换调色板图像，只需打开 PictureBox 控件的属性，并使用其 Image 属性选择新图像即可。高度可能更短或更高，但非常重要的是，你要保持与编辑器中当前图像相同的宽度！当前图像横向有五个瓦片。只要你想使用的任何替换调色板图像横向都有相同的五个瓦片，替换后的调色板图像就应该可以正常工作！

**提示**

如果你替换了瓦片调色板，请务必将 picPalette.Height 属性更改为与新调色板图像的实际高度匹配。

## 快速浏览源代码

就像我之前提到的，我们不会逐行查看关卡编辑器的所有源代码，只看最有趣和最相关的部分。有大量代码是用于使窗体控件工作的，我们不需要逐一介绍那些相当琐碎的代码。那么，让我们开始吧。首先，需要以下 .NET Framework 命名空间：

```
using System;
using System.Xml;
using System.IO;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Runtime.InteropServices;
```

最后一个，InteropServices，是个奇怪的家伙！原来，我们需要它来启用编辑器中的鼠标滚轮支持。虽然我们不能左右滚动，但可以通过将鼠标滚轮链接到垂直滚动条，在瓦片调色板和编辑器窗口中上下滚动——这需要 InteropServices 命名空间。

接下来，我们有两个结构。首先，tilemapStruct 包含瓦片字段。然后，selectionStruct 是用于处理瓦片调色板的辅助结构。

```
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
```

```
public struct selectionStruct
{
    public int index;
    public int oldIndex;
    public int x, y;
}
```

接下来，我们有 Form1 类定义、全局变量以及启动和关闭事件。IMessageFilter 基类使鼠标滚轮能够与滚动条控件配合工作。

```
public partial class Form1 : Form,IMessageFilter
{
    const int paletteColumns = 5;
    const int mapSize = 128;
    Bitmap drawArea;
    int mousex, mousey;
    Graphics gfx;
    int gridx, gridy;
    Bitmap selectedBitmap;
    Graphics gfxSelected;
    Font fontArial;
    string g_filename = "";
    tilemapStruct[] tilemap;
    int paletteIndex = 0;
    int selectedPaletteTile = 0;
    selectionStruct selectedTile;

    private void Form1_FormClosed(object sender, FormClosedEventArgs e)
    {
        gfx.Dispose();
        drawArea.Dispose();
        gfxSelected.Dispose();
        selectedBitmap.Dispose();
    }

    public Form1()
    {
        InitializeComponent();
        Application.AddMessageFilter(this);

        //create tilemap
        tilemap = new tilemapStruct[mapSize*mapSize];

        //set up level drawing surface
        drawArea = new Bitmap(pictureBox1.Size.Width, pictureBox1.Size.Height);
        pictureBox1.Image = drawArea;
        gfx = Graphics.FromImage(drawArea);

        //selected image
        selectedBitmap = new Bitmap(picSelected.Size.Width, picSelected.Size.Height);
        picSelected.Image = selectedBitmap;
        gfxSelected = Graphics.FromImage(selectedBitmap);

        //create font
        fontArial = new Font("Arial Narrow", 8);
    }
}
```

接下来是一些看起来非常糟糕的代码——利用核心 Windows 消息系统为垂直滚动条添加鼠标滚轮支持。

```
//adds mouse wheel support to scrollable controls
[DllImport("user32.dll")]
private static extern IntPtr WindowFromPoint(Point pt);
[DllImport("user32.dll")]
private static extern IntPtr SendMessage(IntPtr hWnd, int msg, IntPtr wp, IntPtr lp);
public bool PreFilterMessage(ref Message m)
{
    if (m.Msg == 0x20a)
    {
        Point pos = new Point(m.LParam.ToInt32() & 0xffff, m.LParam.ToInt32() >> 16);
        IntPtr hWnd = WindowFromPoint(pos);
        if (hWnd != IntPtr.Zero & hWnd != m.HWnd & Control.FromHandle(hWnd) != null)
        {
            SendMessage(hWnd, m.Msg, m.WParam, m.LParam);
            return true;
        }
    }
    return false;
}
```

现在，这里有一个非常重要的函数！从本质上讲，这基本上是我们借用的精灵动画代码，用于让瓦片调色板作为单个大图像工作。当你选择一个瓦片时，程序会根据调色板图像的尺寸以及已知因素（例如横向有五个瓦片，每个瓦片的大小为 32x32 像素）来判断你点击了哪个瓦片。只有当我们想要将瓦片尺寸更改为除此尺寸以外的其他尺寸时，这段代码才需要关注。

```
public void setSelectedTile()
{
    int sx = (selectedPaletteTile % paletteColumns) * 33;
    int sy = (selectedPaletteTile / paletteColumns) * 33;
    Rectangle src = new Rectangle(sx, sy, 32, 32);
    Rectangle dst = new Rectangle(0, 0, 32, 32);
    gfxSelected.DrawImage(picPalette.Image, dst, src, GraphicsUnit.Pixel);
    picSelected.Image = selectedBitmap;
}
```

