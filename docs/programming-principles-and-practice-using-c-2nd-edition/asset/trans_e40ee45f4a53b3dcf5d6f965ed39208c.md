

Widget 及我们在此使用的小部件（如 Button、Menu 等）的定义位于 GUI.h 中。

### 16.4.2 按钮

按钮是我们处理的最简单的小部件。它所做的就是在我们单击它时调用一个回调：

```
class Button : public Widget {
public:
    Button(Point xy, int ww, int hh, const string& s, Callback cb)
        :Widget(xy,ww,hh,s,cb) { }
    void attach(Window& win);
};
```

仅此而已。attach() 函数包含所有（相对）混乱的 FLTK 代码。我们已将解释放至附录 E（在阅读第 17 章和第 18 章之前不要阅读）。目前，请只需注意，定义一个简单的小部件并不特别困难。

我们不涉及按钮（及其他小部件）在屏幕上外观这一有些复杂且混乱的问题。问题在于选择几乎是无限的，且某些系统规定了特定的样式。此外，从编程技术角度来看，表达按钮外观并不需要真正新的东西。如果你感到绝望，我们指出，在按钮上放置一个 Shape 不会影响按钮的功能——而且你知道如何让一个 Shape 看起来像任何东西。

### 16.4.3 In_box 和 Out_box

我们提供两个小部件用于将文本输入到程序中及从程序中输出文本：

```
struct In_box : Widget {
    In_box(Point xy, int w, int h, const string& s)
        :Widget(xy,w,h,s,0) { }
    int get_int();
    string get_string();
    void attach(Window& win);
};
```

```
struct Out_box : Widget {
    Out_box(Point xy, int w, int h, const string& s)
        : Widget{xy,w,h,s,0} { }
    void put(int);
    void put(const string&);
    void attach(Window& win);
};
```

一个 `In_box` 可以接受键入其中的文本，我们可以使用 `get_string()` 将该文本读为字符串，或使用 `get_int()` 将其读为整数。如果你想知道是否已输入文本，可以使用 `get_string()` 进行读取，并查看是否得到空字符串：

```
string s = some_in_box.get_string();
if (s == "") {
    // deal with missing input
}
```

一个 `Out_box` 用于向用户显示某条消息。类比于 `In_box`，我们可以使用 `put()` 放入整数或字符串。§16.5 给出了 `In_box` 和 `Out_box` 的使用示例。

我们本可以提供 `get_floating_point()`、`get_complex()` 等，但未费心这样做，因为你可以获取字符串，将其放入 `stringstream` 中，并以这种方式进行任何喜欢的输入格式化（§11.4）。

### 16.4.4 菜单

我们提供一个非常简单的菜单概念：

```
struct Menu : Widget {
    enum Kind { horizontal, vertical };
    Menu(Point xy, int w, int h, Kind kk, const string& label);
    Vector_ref<Button> selection;
    Kind k;
    int offset;
    int attach(Button& b); // attach Button to Menu
    int attach(Button* p); // attach new Button to Menu
    void show() // show all buttons
    {
        for (unsigned int i = 0; i < selection.size(); ++i)
            selection[i].show();
    }
    void hide(); // hide all buttons
    void move(int dx, int dy); // move all buttons
    void attach(Window& win); // attach all buttons to Window win
};
```

菜单基本上是一个按钮向量。和往常一样，Point xy 是左上角。宽度和高度用于在按钮添加到菜单时调整其大小。示例请参见 §16.5 和 §16.7。每个菜单按钮（“菜单项”）都是一个独立的小部件，作为参数传递给 Menu 的 attach()。反过来，Menu 提供一个 attach() 操作，将其所有按钮附加到 Window。Menu 使用 Vector_ref（§13.10，§E.4）来跟踪其按钮。如果你想要一个“弹出式”菜单，则需要自己制作；请参见 §16.7。

### 16.5 示例

为了更好地了解基本 GUI 设施，请考虑一个涉及输入、输出和少量图形的简单应用程序的窗口：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_598_0.png)

该程序允许用户显示一系列线段（开放折线；§13.6），这些线段由一系列坐标对指定。其思路是用户反复在“下一个 x”和“下一个 y”框中输入 (x,y) 坐标；每输入一对后，用户点击“下一点”按钮。

最初，“当前 (x,y)”框为空，程序等待用户输入第一个坐标对。完成后，起点出现在“当前 (x,y)”框中，每输入一个新的坐标对就会绘制一条线段：从当前点（其坐标显示在“当前 (x,y)”框中）到新输入的 (x,y) 绘制一条线段，该 (x,y) 成为新的当前点。

这会绘制一条开放折线。当用户对这项活动感到厌倦时，可以使用“退出”按钮退出。这相当简单明了，程序使用了几个有用的 GUI 设施：文本输入和输出、线段绘制以及多个按钮。上面的窗口显示了输入两个坐标对后的结果；输入七个后可以得到如下结果：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_599_0.png)

让我们定义一个表示此类窗口的类。这相当简单：

```
struct Lines_window : Window {
    Lines_window(Point xy, int w, int h, const string& title);
    Open_polyline lines;
private:
    Button next_button;     // add (next_x,next_y) to lines
    Button quit_button;
    In_box next_x;
    In_box next_y;
    Out_box xy_out;
    void next();
    void quit();
};
```

该线段表示为开放折线。按钮和框被声明（作为 Button、In_box 和 Out_box），并且为每个按钮定义了实现所需操作的成员函数。我们决定消除“样板”回调函数，改用 lambda 表达式。

Lines_window 的构造函数初始化所有内容：

```
Lines_window::Lines_window(Point xy, int w, int h, const string& title)
    :Window(xy,w,h,title),
      next_button(Point(x_max()-150,0), 70, 20, "Next point",
              [](Address, Address pw) {reference_to<Lines_window>(pw).next();}),
      quit_button(Point(x_max()-70,0), 70, 20, "Quit",
              [](Address, Address pw) {reference_to<Lines_window>(pw).quit();}),
      next_x(Point(x_max()-310,0), 50, 20, "next x:"),
      next_y(Point(x_max()-210,0), 50, 20, "next y:"),
      xy_out(Point(100,0), 100, 20, "current (x,y):")
{
    attach(next_button);
    attach(quit_button);
    attach(next_x);
    attach(next_y);
    attach(xy_out);
    attach(lines);
}
```

也就是说，每个小部件都被构造，然后附加到窗口。

“退出”按钮删除窗口。这是使用 FLTK 中一种奇特的惯用法完成的，即简单地隐藏它：

```
void Lines_window::quit()
{
    hide();        // curious FLTK idiom to delete window
}
```

所有实际工作都在“下一点”按钮中完成：它读取一对坐标，更新开放折线，更新位置读数，并重绘窗口：

```
void Lines_window::next()
{
    int x = next_x.get_int();
    int y = next_y.get_int();
    lines.add(Point(x,y));

    // update current position readout:
    ostringstream ss;
    ss << "(" << x << "," << y << ")";
    xy_out.put(ss.str());

    redraw();
}
```

这一切都很明显。我们使用 get_int() 从 In_box 中获取整数坐标。我们使用 ostringstream 格式化要放入 Out_box 的字符串；str() 成员函数允许我们获取 ostringstream 中的字符串。这里的最终 redraw() 用于向用户呈现结果；在调用 Window 的 redraw() 之前，旧图像仍留在屏幕上。那么，这个程序有什么奇怪和不同之处呢？让我们看看它的 main()：

```
#include "GUI.h"

int main()
try {
    Lines_window win(Point(100,100),600,400,"lines");
    return gui_main();
}
catch(exception& e) {
    cerr << "exception: " << e.what() << "\n";
    return 1;
}
catch (...) {
    cerr << "Some exception\n";
    return 2;
}
```

那里基本上什么都没有！main() 的函数体只是我们窗口 win 的定义，以及对 gui_main() 函数的调用。没有其他函数、if、switch 或循环——没有我们在第 6 章和第 7 章中看到的那种代码——只是一个变量定义和对 gui_main() 函数的调用，而 gui_main() 本身只是对 FLTK 的 run() 的调用。再深入看，我们可以发现 run() 只是一个无限循环：

```
while(wait());
```

