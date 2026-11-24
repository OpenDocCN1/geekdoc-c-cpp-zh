

等待后，wait_for_button() 需要重置 button_pushed 并 redraw() 窗口，以确保我们所做的任何更改都能在屏幕上看到。所以它就是这样做的。

## 16.4 按钮和其他小部件

我们这样定义一个按钮：

```
struct Button : Widget {
 Button(Point xy, int w, int h, const string& label, Callback cb);
 void attach(Window&);
 };
```

因此，Button 是一个带有位置 (xy)、大小 (w,h)、文本标签 (label) 和回调 (cb) 的 Widget。基本上，屏幕上出现的任何带有关联动作（例如回调）的东西都是 Widget。

### 16.4.1 小部件

是的，widget 确实是一个技术术语。对 widget 更具描述性但不那么生动的名称是 control。我们使用 widget 来定义通过 GUI（图形用户界面）与程序交互的形式。我们的 Widget 接口类如下所示：

```
class Widget {
 // Widget is a handle to an FL_widget — it is “not” an FL_widget
 // we try to keep our interface classes at arm’s length from FLTK
 public:
 Widget(Point xy, int w, int h, const string& s, Callback cb);
 virtual void move(int dx, int dy);
 virtual void hide();
 virtual void show();
 virtual void attach(Window&) = 0;
 Point loc;
 int width;
 int height;
 string label;
 Callback do_it;
 protected:
 Window* own; // every Widget belongs to a Window
 FL_Widget* pw; // connection to the FLTK Widget
 };
```

Widget 有两个有趣的函数，我们可以用于 Button（以及任何其他从 Widget 派生的类，例如 Menu；参见 §16.7）：

- hide() 使 Widget 不可见。
- show() 使 Widget 再次可见。

Widget 初始状态为可见。

就像 Shape 一样，我们可以在 Window 中 move() 一个 Widget，并且在使用前必须将其 attach() 到一个 Window。请注意，我们将 attach() 声明为纯虚函数（§14.3.5）：每个从 Widget 派生的类都必须定义什么是附加到 Window。事实上，正是在 attach() 中创建系统级小部件。attach() 函数从 Window 调用，作为 Window 实现其自身 attach() 的一部分。基本上，连接窗口和小部件是一场微妙的小舞蹈，各方都要做好自己的部分。结果是 Window 了解其小部件，而每个小部件都知道其窗口：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_578_0.png)

请注意，Window 不知道它处理的是什么类型的 Widget。如 §14.4–5 所述，我们使用基本面向对象编程来确保 Window 可以处理每种类型的 Widget。同样，Widget 也不知道它处理的是什么类型的 Window。

我们有点马虎，留出了可访问的数据成员。own 和 pw 成员严格用于派生类的实现，因此我们将它们声明为 protected。

Widget 以及我们在此使用的小部件（Button、Menu 等）的定义位于 GUI.h 中。

### 16.4.2 按钮

Button 是我们处理的最简单的 Widget。它所做的就是在我们单击它时调用一个回调：

```
class Button : public Widget {
 public:
 Button(Point xy, int ww, int hh, const string& s, Callback cb)
 :Widget(xy,ww,hh,s,cb) { }

 void attach(Window& win);

 };
```

就这些。attach() 函数包含所有（相对）混乱的 FLTK 代码。我们将解释放到了附录 E（在阅读第 17 和 18 章之前不要阅读）。目前，请只需注意，定义一个简单的 Widget 并不特别困难。

我们不处理按钮（和其他 Widget）在屏幕上外观这一有些复杂和混乱的问题。问题在于选择几乎是无限的，并且某些系统规定了某些样式。此外，从编程技术角度来看，表达按钮外观并不需要真正新的东西。如果你感到绝望，我们指出，在按钮上放置一个 Shape 不会影响按钮的功能——而且你知道如何让一个 Shape 看起来像任何东西。

### 16.4.3 In_box 和 Out_box

我们提供两个 Widget 用于将文本输入和输出我们的程序：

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
 :Widget(xy,w,h,s,0) { }
 void put(int);
 void put(const string&);

 void attach(Window& win);

 };
```

In_box 可以接受键入其中的文本，我们可以使用 get_string() 将该文本读为字符串，或使用 get_int() 读为整数。如果你想知道是否输入了文本，可以使用 get_string() 读取并查看是否得到空字符串：

```
string s = some_inbox.get_string();
if (s == "") {
    // deal with missing input
}
```

Out_box 用于向用户显示某些消息。类比于 In_box，我们可以 put() 整数或字符串。§16.5 给出了 In_box 和 Out_box 的使用示例。

我们本可以提供 get_floating_point()、get_complex() 等，但我们没有费心，因为你可以获取字符串，将其插入 stringstream，并以这种方式进行任何你喜欢的输入格式化（§11.4）。

### 16.4.4 菜单

我们提供一个非常简单的菜单概念：

```
struct Menu : Widget {
    enum Kind { horizontal, vertical };
    Menu(Point xy, int w, int h, Kind kk, const string& label);
    Vector_ref<Button> selection;
    Kind k;
    int offset;
    int attach(Button& b); // attach button to Menu
    int attach(Button* p); // attach new button to Menu

    void show() // show all buttons
    {
        for (unsigned int i = 0; i<selection.size(); ++i)
            selection[i].show();
    }

    void hide(); // hide all buttons
    void move(int dx, int dy); // move all buttons

    void attach(Window& win); // attach all buttons to Window win
};
```

Menu 基本上是一个按钮向量。像往常一样，Point xy 是左上角。宽度和高度用于在按钮添加到菜单时调整其大小。有关示例，请参见 §16.5 和 §16.7。每个菜单按钮（“菜单项”）都是一个独立的 Widget，作为参数传递给 Menu 的 attach()。反过来，Menu 提供一个 attach() 操作，将其所有 Button 附加到 Window。Menu 使用 Vector_ref（§13.10，§E.4）来跟踪其 Button。如果你想要一个“弹出”菜单，你必须自己制作；请参见 §16.7。

## 16.5 示例

为了更好地了解基本 GUI 设施，请考虑一个涉及输入、输出和少量图形的简单应用程序的窗口：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_581_0.png)

该程序允许用户显示一系列线条（开放折线；§13.6），这些线条指定为一系列坐标对。其思想是用户反复在“下一个 x”和“下一个 y”框中输入 (x,y) 坐标；每输入一对后，用户单击“下一个点”按钮。

最初，“当前 (x,y)”框为空，程序等待用户输入第一个坐标对。完成后，起点出现在“当前 (x,y)”框中，每输入一个新的坐标对就会绘制一条线：从当前点（其坐标显示在“当前 (x,y)”框中）到新输入的 (x,y) 绘制一条线，该 (x,y) 成为新的当前点。

这将绘制一条开放折线。当用户对这项活动感到厌倦时，有“退出”按钮用于退出。这非常简单直接，程序使用了几个有用的 GUI 设施：文本输入和输出、线条绘制以及多个按钮。上面的窗口显示了输入两个坐标对后的结果；输入七个后，我们可以得到这个：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_582_0.png)

让我们定义一个表示此类窗口的类。这非常简单直接：

```
struct Lines_window : Window {
    Lines_window(Point xy, int w, int h, const string& title );
    Open_polyline lines;
    private:
    Button next_button;     // add (next_x,next_y) to lines
    Button quit_button;
    In_box next_x;
    In_box next_y;
    Out_box xy_out;
    static void cb_next(Address, Address); // callback for next_button
    void();
    static void cb_quit(Address, Address); // callback for quit_button
    void quit();
};
```

线条表示为 Open_polyline。按钮和框被声明（作为 Buttons、In_boxes 和 Out_boxes），并且为每个按钮定义了一个实现所需操作的成员函数，连同其“样板”回调函数。

Lines_window 的构造函数初始化一切：

