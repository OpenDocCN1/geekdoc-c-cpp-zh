

## PART IV

## 为 Kinect 创建用户界面

- CHAPTER 9 你就是鼠标！ .................... 149
- CHAPTER 10 Kinect 控件.................... 163
- CHAPTER 11 使用 Kinect 创建增强现实 ....... 185

## 你就是鼠标！

Kinect 显然是一种与计算机通信的新方式。应用程序世界在鼠标在计算机科学远古时代引入后，很快就利用了鼠标的多功能性，而现在的应用程序必须进化，以考虑通过 Kinect 传感器获取输入数据的新方式。

在鼠标发明之前，用户界面全部基于键盘。用户必须输入方向和数据，并且必须使用 Tab 键在一个字段和另一个字段之间移动。屏幕基于文本框和文本块。

然后鼠标出现了，用户界面很快开始改变并适应向计算机提供输入的新方式。图形用户界面（GUIs）出现了，用户开始使用鼠标操作它们并与之交互。

这一过程将在 Kinect 上重复。目前，界面设计用于与鼠标、键盘、触摸板或触摸屏一起使用。这些界面尚未准备好用于 Kinect，而 Kinect 也不够精确，无法有效地在屏幕上移动光标——暂时还不行。

计算机界面必须进化，但在此之前，你可以考虑使用 Kinect 来控制鼠标——但有一些限制。

首先，在办公室尝试使用 Kinect 来控制鼠标以用于工作应用程序可能不是个好主意。人体的设计并非为了让某人轻松长时间举起双手，尤其是在坐着时，因此通过 Kinect 传感器控制你在办公桌前坐着使用的应用程序是有局限性的。

但是，你可以考虑在可以站立的情况下使用 Kinect 来控制鼠标，因为在这种姿势下，移动手部更加容易。

在本章中，你将发现如何使用 Kinect 控制鼠标指针，以及如何减少抖动（传感器提供的值的不希望的偏差）以获得更平滑的移动。

### 控制鼠标指针

在查看控制鼠标所需的 Kinect 特定代码之前，你必须导入一个名为 SendInput 的 Win32 函数 (http://pinvoke.net/default.aspx/user32/SendInput.html)。此函数可以向计算机屏幕上最顶层的窗口发送 Windows 消息，以控制输入（鼠标、键盘、硬件）。它使用在名为 enum.cs 的文件中定义的一些基本 Win32 结构，如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;

namespace Kinect.Toolbox
{

}
```

```
[Flags]
internal enum MouseEventDataXButtons : uint
{
    Nothing = 0x00000000,
    XBUTTON1 = 0x00000001,
    XBUTTON2 = 0x00000002
}
```

```
[Flags]
internal enum MOUSEEVENTF : uint
{
    ABSOLUTE = 0x8000,
    HWHEEL = 0x01000,
    MOVE = 0x0001,
    MOVE_NOCOALESCE = 0x2000,
    LEFTDOWN = 0x0002,
    LEFTUP = 0x0004,
    RIGHTDOWN = 0x0008,
    RIGHTUP = 0x0010,
    MIDDLEDOWN = 0x0020,
    MIDDLEUP = 0x0040,
    VIRTUALDESK = 0x4000,
    WHEEL = 0x0800,
    XDOWN = 0x0080,
    XUP = 0x0100
}
```

MOUSEINPUT 结构提供两个成员（dx 和 dy）来定义相对于当前位置的鼠标偏移量。它包含在一个更全局的结构 INPUT 中（你也必须将其包含在 enum.cs 文件中）：

```
[StructLayout(LayoutKind.Explicit)]
internal struct INPUT
{
    [FieldOffset(0)]
    internal int type;
    [FieldOffset(4)]
    internal MOUSEINPUT mi;

    public static int Size
    {
        get { return Marshal.SizeOf(typeof(INPUT)); }
    }
}
```

完整的结构包括键盘和硬件输入的成员，但对于我们的应用程序来说不需要。

你现在可以创建以下类来处理鼠标控制：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;

namespace Kinect.Toolbox
{
    public static class MouseInterop
    {
        [DllImport("user32.dll")]
        private static extern uint SendInput(int nInputs, INPUT[] inputs, int size);

        static bool leftClickDown;

        public static void ControlMouse(int dx, int dy, bool leftClick)
        {
            INPUT[] inputs = new INPUT[2];

            inputs[0] = new INPUT();
            inputs[0].type = 0;
            inputs[0].mi.dx = dx;
            inputs[0].mi.dy = dy;
            inputs[0].mi.dwFlags = MOUSEEVENTF.MOVE;

            if ((leftClickDown && leftClick))
            {
                inputs[1] = new INPUT();
                inputs[1].type = 0;
                inputs[1].mi.dwFlags = MOUSEEVENTF.LEFTDOWN;
                leftClickDown = true;
            }
            else if (leftClickDown && !leftClick)
            {
                inputs[1] = new INPUT();
                inputs[1].type = 0;
                inputs[1].mi.dwFlags = MOUSEEVENTF.LEFTUP;
                leftClickDown = false;
            }
            SendInput(inputs.Length, inputs, INPUT.Size);
        }
    }
}
```

请注意，ControlMouse 方法的代码相当明显。你只需创建第一个 INPUT 值来设置鼠标位置。

注意 使用 MOUSEEVENTF.MOVE 来指定位置偏移量，并使用 MOUSEEVENTF.ABSOLUTE 来指定绝对位置。

第二个 INPUT 值用于控制左键单击。你使用 leftClickDown 布尔值来处理 Up/Down 事件对。

### 使用骨骼分析移动鼠标指针

使用骨骼流，你可以跟踪一只手并使用其位置来移动鼠标。这相当容易实现，因为从屏幕的角度来看，手的位置可以直接映射到屏幕空间。

### 基本方法

这种第一种方法相当简单；你只需使用 Tools.Convert 方法来获取手位置的二维（2D）投影值：

```
public static Vector2 Convert(KinectSensor sensor, SkeletonPoint position)
{
    float width = 0;
    float height = 0;
    float x = 0;
    float y = 0;
    if (sensor.ColorStream.IsEnabled)
    {
    var colorPoint =
    sensor.MapSkeletonPointToColor(position, sensor.ColorStream.Format);
    x = colorPoint.X;
    y = colorPoint.Y;
    }
    switch (sensor.ColorStream.Format)
    {
    case ColorImageFormat.RawYuvResolution640x480Fps15:
    case ColorImageFormat.RgbResolution640x480Fps30:
    case ColorImageFormat.YuvResolution640x480Fps15:
        width = 640;
        height = 480;
        break;
    case ColorImageFormat.RgbResolution1280x960Fps12:
        width = 1280;
        height = 960;
        break;
    }
}
else if (sensor.DepthStream.IsEnabled)
{
    var depthPoint =
    sensor.MapSkeletonPointToDepth(position, sensor.DepthStream.Format);
    x = depthPoint.X;
    y = depthPoint.Y;

    switch (sensor.DepthStream.Format)
    {
    case DepthImageFormat.Resolution80x60Fps30:
        width = 80;
        height = 60;
        break;
    case DepthImageFormat.Resolution320x240Fps30:
        width = 320;
        height = 240;
        break;
    case DepthImageFormat.Resolution640x480Fps30:
        width = 640;
        height = 480;
        break;
    }
}
else
{
    width = 1;
    height = 1;
}
return new Vector2(x / width, y / height);
}
```

使用此方法，你可以创建以下类：

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Windows.Forms; // You must add a reference to this assembly in your project
using System.Windows.Media.Media3D;
using Microsoft.Kinect;

namespace Kinect.Toolbox
```

