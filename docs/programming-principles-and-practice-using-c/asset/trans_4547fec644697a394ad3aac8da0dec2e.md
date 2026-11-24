

稍后（第 16 章），我们将添加 GUI（用户交互）类：

- Button、In_box、Menu 等。

我们可以轻松添加更多类（某种意义上的“轻松”），例如

- Spline、Grid、Block_chart、Pie_chart 等。

然而，定义或描述一个具有所有功能的完整 GUI 框架超出了本书的范围。

## 12.7 使用 Shape 原语

在本节中，我们将带你了解图形库的一些基础设施：Simple_window、Window、Shape、Text、Polygon、Line、Lines、Rectangle、Color、Line_style、Point、Axis。目的是让你大致了解可以用这些设施做什么，但尚未详细理解其中任何一个类。在接下来的章节中，我们将探讨每个类的设计。

现在我们将逐行讲解一个简单的程序，解释代码并展示每行在屏幕上的效果。当你运行程序时，你会看到当我们向窗口添加图形并修改现有图形时，图像是如何变化的。基本上，我们通过观察程序的执行过程来“动画化”代码的进展。

### 12.7.1 图形头文件和 main

首先，我们包含定义图形和 GUI 设施接口的头文件：

```cpp
#include "Window.h" // a plain window
#include "Graph.h"
```

或

```cpp
#include "Simple_window.h" // if we want that "Next" button
#include "Graph.h"
```

你可能已经猜到，Window.h 包含与窗口相关的设施，Graph.h 包含将图形（包括文本）绘制到窗口中的设施。这些设施定义在 Graph_lib 命名空间中。为了简化表示法，我们使用命名空间指令使 Graph_lib 中的名称直接在我们的程序中可用：

```cpp
using namespace Graph_lib;
```

与往常一样，main() 包含我们想要执行（直接或间接）的代码，并处理异常：

```cpp
int main()
try
{
    // ... here is our code ...
}
catch(exception& e) {
    // some error reporting
    return 1;
}
catch(...) {
    // some more error reporting
    return 2;
}
```

### 12.7.2 几乎空白的窗口

这里我们不讨论错误处理（参见第 5 章，特别是 §5.6.3），而是直接进入 main() 中的图形：

```cpp
Point tl(100,100); // top left corner of our window
Simple_window win(tl,600,400,"Canvas");
// screen coordinate tl for top left corner
// window size(600*400)
// title: Canvas
win.wait_for_button(); // display!
```

这将创建一个 Simple_window，即带有“Next”按钮的窗口，并在屏幕上显示它。显然，我们需要包含 Simple_window.h 而不是 Window.h 才能得到 Simple_window。这里我们明确指定了窗口在屏幕上的位置：其左上角位于 Point(100,100)。这靠近屏幕左上角，但又不算太近。显然，Point 是一个类，其构造函数接受一对整数并将其解释为 (x,y) 坐标对。我们本可以写成

```cpp
Simple_window win(Point(100,100),600,400,"Canvas");
```

然而，我们想多次使用点 (100,100)，所以给它一个符号名称更方便。600 是窗口的宽度，400 是高度，Canvas 是我们想放在窗口框架上的标签。

要真正将窗口绘制到屏幕上，我们必须将控制权交给 GUI 系统。我们通过调用 win.wait_for_button() 来实现这一点，结果是：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_448_0.png)

在我们窗口的背景中，我们看到一台笔记本电脑屏幕（为此次场合稍作整理）。对于对无关细节感到好奇的人，我们可以告诉你，我站在安提布的毕加索图书馆附近，隔着海湾拍摄了尼斯的照片。部分隐藏在后面的黑色控制台窗口是运行我们程序的那个窗口。有一个控制台窗口有点丑陋且不必要，但它的优势在于，如果一个部分调试过的程序陷入无限循环且不肯退出，它为我们提供了一种有效的杀死窗口的方法。如果你仔细看，你会注意到我们正在运行 Microsoft C++ 编译器，但你也可以使用其他编译器（例如 Borland 或 GNU）。

在其余的演示中，我们将消除窗口周围的干扰，只显示该窗口本身：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_449_0.png)

窗口的实际大小（以英寸为单位）取决于你屏幕的分辨率。有些屏幕的像素比其他屏幕大。

### 12.7.3 坐标轴

一个几乎空白的窗口不太有趣，所以我们最好添加一些信息。我们想显示什么？只是为了提醒你，图形不仅仅是好玩的，我们将从一些严肃且有些复杂的东西开始：一个坐标轴。没有坐标轴的图表通常是一种耻辱。没有坐标轴，你根本不知道数据代表什么。也许你在某些伴随文本中已经解释了一切，但添加坐标轴要安全得多；人们通常不阅读解释，而且一个漂亮的图形表示常常与其原始上下文分离。所以，图表需要坐标轴：

```cpp
Axis xa(Axis::x, Point(20,300), 280, 10, "x axis");    // make an Axis
    // an Axis is a kind of Shape
    // Axis::x means horizontal
    // starting at (20,300)
    // 280 pixels long
    // 10 "notches"
    // label the axis "x axis"

win.attach(xa);    // attach xa to the window, win
win.set_label("Canvas #2");    // relabel the window
win.wait_for_button();    // display!
```

操作顺序是：创建坐标轴对象，将其添加到窗口，最后显示它：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_450_0.png)

我们可以看到 Axis::x 是一条水平线。我们看到所需数量的“刻度”（10）和标签“x axis”。通常，标签会解释坐标轴和刻度代表什么。自然，我们选择将 x 轴放在窗口底部附近。在实际生活中，我们会用符号常量来表示高度和宽度，这样我们就可以将“底部上方”称为类似 y_max-bottom_margin 的东西，而不是使用“魔术常量”，例如 300（§4.3.1，§15.6.2）。

为了帮助识别我们的输出，我们使用 Window 的成员函数 set_label() 将屏幕重新标记为 Canvas #2。

现在，让我们添加一个 y 轴：

```cpp
Axis ya(Axis::y, Point(20,300), 280, 10, "y axis");
ya.set_color(Color::cyan); // choose a color
ya.label.set_color(Color::dark_red); // choose a color for the text
win.attach(ya);
win.set_label("Canvas #3");
win.wait_for_button(); // display!
```

只是为了展示一些功能，我们将 y 轴着色为青色，标签着色为深红色。

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_451_0.png)

我们实际上并不认为为 x 轴和 y 轴使用不同颜色是个好主意。我们只是想向你展示如何设置图形及其单个元素的颜色。使用大量颜色不一定是个好主意。特别是，初学者往往用色热情多于品味。

### 12.7.4 绘制函数

接下来呢？我们现在有一个带有坐标轴的窗口，所以绘制一个函数似乎是个好主意。我们创建一个表示正弦函数的图形并将其附加：

```cpp
Function sine(sin,0,100,Point(20,150),1000,50,50); // sine curve
// plot sin() in the range [0:200] with (0,0) at (20,150)
// using 1000 points; scale x values *50, scale y values *50

win.attach(sine);
win.set_label("Canvas #4");
win.wait_for_button();
```

在这里，名为 sine 的 Function 将使用标准库函数 sin() 生成值来绘制正弦曲线。我们将在 §15.3 中解释绘制函数的细节。目前，只需注意，要绘制一个函数，我们必须说明它从哪里开始（一个 Point）以及我们想查看哪一组输入值（一个范围），并且我们需要提供一些关于如何将这些信息“压缩”到窗口中的信息（缩放）：

