

向屏幕（一个控制台窗口）输出若干行，不时停下来接收来自键盘的输入。例如：

```cpp
// define variables and/or compute values, produce output
cin >> var;     // wait for input
```

从实现角度来看，这两种程序截然不同。当你的程序执行 `cin >> var` 时，它会停止并等待“系统”将你输入的字符返回。然而，负责照顾你的屏幕并在你使用时跟踪鼠标的系统（图形用户界面系统）采用的是相当不同的模型：GUI 会跟踪鼠标的位置以及用户正在用鼠标做什么（单击等）。当你的程序需要一个动作时，它必须

- 告诉 GUI 要查找什么（例如，“有人单击了‘Next’按钮”）
- 告诉当有人这样做时要执行什么操作
- 等待直到 GUI 检测到程序感兴趣的动作

这里新颖且不同之处在于，GUI 不会简单地返回到我们的程序；它被设计为对不同的用户操作做出不同响应，例如单击众多按钮之一、调整窗口大小、在窗口被另一个窗口遮挡后重绘窗口，以及弹出弹出式菜单。

起初，我们只想说：“请在有人单击我的按钮时叫醒我”；也就是说，“请在有人单击鼠标按钮且光标位于显示我按钮图像的矩形区域内时，继续执行我的程序。”这几乎是我们能想象到的最简单的动作。然而，这样的操作并非由“系统”提供，所以我们自己编写了一个。了解如何实现这一点是理解 GUI 编程的第一步。

## 16.3 一个简单的窗口

基本上，“系统”（由 GUI 库和操作系统组合而成）会持续跟踪鼠标的位置及其按钮是否被按下。程序可以对屏幕的某个区域表达兴趣，并要求“系统”在发生“有趣的事情”时调用一个函数。在此特定情况下，我们要求系统在鼠标按钮在“我们的按钮”上被单击时调用我们的一个函数（一个“回调函数”）。为此，我们必须

- 定义一个按钮
- 将其显示出来
- 为 GUI 调用定义一个函数
- 告诉 GUI 该按钮和该函数
- 等待 GUI 调用我们的函数

让我们来做。按钮是 Window 的一部分，因此（在 Simple_window.h 中）我们定义类 Simple_window 以包含成员 next_button：

```cpp
struct Simple_window : Graph_lib::Window {
    Simple_window(Point xy, int w, int h, const string& title);

    void wait_for_button();    // simple event loop

private:
    Button next_button;      // the “Next” button
    bool button_pushed;      // implementation detail

    static void cb_next(Address, Address);  // callback for next_button
    void next();         // action to be done when next_button is pressed
};
```

显然，Simple_window 派生自 Graph_lib 的 Window。我们所有的窗口都必须直接或间接地派生自 Graph_lib::Window，因为它是（通过 FLTK）将我们的窗口概念与系统的窗口实现连接起来的类。有关 Window 实现的详细信息，请参见 §E.3。

我们的按钮在 Simple_window 的构造函数中初始化：

```cpp
Simple_window::Simple_window(Point xy, int w, int h, const string& title)
    : Window(xy,w,h,title),
      next_button(Point(x_max()-70,0), 70, 20, "Next", cb_next),
      button_pushed(false)
{
    attach(next_button);
}
```

不出所料，Simple_window 将其位置（xy）、大小（w,h）和标题（title）传递给 Graph_lib 的 Window 来处理。接下来，构造函数用位置（Point(x_max()-70,0)；大约是右上角）、大小（70,20）、标签（“Next”）和“回调”函数（cb_next）来初始化 next_button。前四个参数与我们对 Window 所做的完全平行：我们在屏幕上放置一个矩形形状并让它。

最后，我们将 next 按钮 attach() 到我们的 Simple_window；也就是说，我们告诉窗口它必须在按钮的位置显示该按钮，并确保 GUI 系统知道它。

button_pushed 成员是一个相当晦涩的实现细节；我们用它来跟踪自上次执行 next() 以来按钮是否被按下。事实上，这里几乎所有内容都是实现细节，因此被声明为 private。忽略实现细节，我们看到

```cpp
struct Simple_window : Graph_lib::Window {
    Simple_window(Point xy, int w, int h, const string& title);
    void wait_for_button(); // simple event loop
    // ...
};
```

也就是说，用户可以创建一个窗口并等待其按钮被按下。

### 16.3.1 一个回调函数

函数 cb_next() 正是这里新颖且有趣的部分。这是我们希望 GUI 系统在检测到对我们按钮的单击时调用的函数。由于我们将该函数交给 GUI 以便 GUI "回调我们"，它通常被称为回调函数。我们使用前缀 cb（代表 "callback"）来指示 cb_next() 的预期用途。这只是为了帮助我们——没有任何语言或库要求这种命名约定。显然，我们选择 cb_next 这个名字是因为它将是我们 "Next" 按钮的回调。cb_next 的定义是一段丑陋的 "样板代码"。在展示那段代码之前，让我们考虑一下这里发生了什么：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_589_0.png)

我们的程序运行在多层“代码”之上。它使用我们的图形库，该图形库使用 FLTK 库实现，而 FLTK 库又使用操作系统设施实现。在一个系统中，可能还有更多层和子层。不知何故，鼠标设备驱动程序检测到的单击必须导致调用我们的函数 cb_next()。我们将 cb_next() 的地址和我们的 Simple_window 的地址通过软件层层传递下去：当“Next”按钮被按下时，“下面”的某些代码会调用 cb_next()。

GUI 系统（和操作系统）可以被用多种语言编写的程序使用，因此它不能对所有用户强加某种漂亮的 C++ 风格。特别是，它不知道我们的 Simple_window 类或我们的 Button 类。事实上，它根本不了解类或成员函数。回调函数所需的类型被选择为可从最低级别的编程中使用，包括 C 和汇编语言。回调函数不返回值，并以两个地址作为其参数。我们可以声明一个遵守这些规则的 C++ 成员函数，如下所示：

```cpp
static void cb_next(Address, Address); // callback for next_button
```

关键字 static 的存在是为了确保 cb_next() 可以作为普通函数被调用，也就是说，不是作为针对特定对象调用的 C++ 成员函数。让系统调用一个合适的 C++ 成员函数会好得多。然而，回调接口必须能从多种语言中使用，所以这就是我们得到的：一个静态成员函数。Address 参数指定 cb_next() 接受的是“内存中某物”的地址作为参数。大多数语言都不了解 C++ 引用，因此我们不能使用那些。编译器并未被告知那些“某物”的类型。我们在这里非常接近硬件，无法获得语言通常提供的帮助。“系统”将调用回调函数，其第一个参数为触发回调的 GUI 实体（Widget）的地址。我们不会使用第一个参数，因此懒得给它命名。第二个参数是包含该 Widget 的窗口的地址：对于 cb_next()，那将是我们的 Simple_window。我们可以这样使用该信息：

```cpp
void Simple_window::cb_next(Address, Address pw)
// call Simple_window::next() for the window located at pw
{
    reference_to<Simple_window>(pw).next();
}
```

reference_to<Simple_window>(pw) 告诉编译器，pw 中的地址应被视为 Simple_window 的地址；也就是说，我们可以将 reference_to<Simple_window>(pw) 用作 Simple_window 的引用。在

