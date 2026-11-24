

请注意，“color menu”按钮现在已隐藏。在菜单使用完毕之前我们不需要它。按下“blue”，我们得到：

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_589_0.png)

线条现在变为蓝色，“color menu”按钮已重新出现。

为实现此功能，我们添加了“color menu”按钮，并修改了“pressed”函数以调整菜单和按钮的可见性。以下是所有修改后的完整 Lines_window：

```
struct Lines_window : Window {
    Lines_window(Point xy, int w, int h, const string& title );
    private:
    // data:
    Open_polyline lines;
    // widgets:
    Button next_button; // add (next_x,next_y) to lines
    Button quit_button; // end program
    In_box next_x;
    In_box next_y;
    Out_box xy_out;
    Menu color_menu;
    Button menu_button;
    void change(Color c) { lines.set_color(c); }
    void hide_menu() { color_menu.hide(); menu_button.show(); }

// actions invoked by callbacks:
void red_pressed() { change(Color::red); hide_menu(); }
void blue_pressed() { change(Color::blue); hide_menu(); }
void black_pressed() { change(Color::black); hide_menu(); }
void menu_pressed() { menu_button.hide(); color_menu.show(); }
void next();
void quit();

// callback functions:
static void cb_red(Address, Address);
static void cb_blue(Address, Address);
static void cb_black(Address, Address);
static void cb_menu(Address, Address);
static void cb_next(Address, Address);
static void cb_quit(Address, Address);
};
```

请注意，除了构造函数外，其他成员均为私有。基本上，这个窗口类就是程序。所有事情都通过其回调函数发生，因此不需要窗口外部的代码。我们稍微整理了一下声明，希望使类更易读。构造函数为其所有子对象提供参数，并将它们附加到窗口上：

```
Lines_window::Lines_window(Point xy, int w, int h, const string& title)
:Window(xy,w,h,title),
color_menu(Point(x_max()-70,30),70,20,Menu::vertical,"color"),
menu_button(Point(x_max()-80,30),80,20,"color menu",cb_menu),
next_button(Point(x_max()-150,0),70,20,"Next point",cb_next),
quit_button(Point(x_max()-70,0),70,20,"Quit",cb_quit),
next_x(Point(x_max()-310,0),50,20,"next x>"),
next_y(Point(x_max()-210,0),50,20,"next y>"),
xy_out(Point(100,0),100,20,"current (x,y):")
{
attach(next_button);
attach(quit_button);
attach(next_x);
attach(next_y);
attach(xy_out);
xy_out.put("no point");
color_menu.attach(new Button(Point(0,0),0,0,"red",cb_red));
color_menu.attach(new Button(Point(0,0),0,0,"blue",cb_blue));
color_menu.attach(new Button(Point(0,0),0,0,"black",cb_black));
attach(color_menu);
color_menu.hide();
attach(menu_button);
attach(lines);
}
```

请注意，初始化器的顺序与数据成员定义的顺序相同。这是编写初始化器的正确顺序。事实上，成员初始化器始终按照其数据成员声明的顺序执行。如果基类或成员构造函数的顺序不正确，一些编译器（乐意地）会发出警告。

## 16.8 调试 GUI 代码

一旦 GUI 程序开始运行，调试通常相当容易：所见即所得。然而，在第一批图形和小部件开始在窗口中出现，甚至在窗口出现在屏幕上之前，往往有一段最令人沮丧的时期。尝试这个 main()：

```
int main()
{
    Lines_window(Point(100,100),600,400,"lines");
    return gui_main();
}
```

你看到错误了吗？无论你看到与否，你都应该尝试一下；程序会编译并运行，但 Lines_window 不会给你绘制线条的机会，你最多只会在屏幕上看到一闪而过的光。你如何在这样的程序中找到错误？

- 可能使用经过充分验证的程序部分（类、函数、库）
- 简化所有新代码，从最简单的版本开始慢慢“生长”程序，并仔细逐行检查代码
- 检查所有链接器设置
- 与已经可以运行的程序进行比较
- 向朋友解释代码

你会发现难以做的一件事是跟踪代码的执行。如果你学会了使用调试器，你就有机会，但在这种情况下，仅仅插入“输出语句”不起作用——问题在于没有任何输出出现。即使是调试器也会遇到问题，因为同时有多件事在进行（“多线程”）——你的代码不是唯一试图与屏幕交互的代码。简化代码和系统地理解代码是关键。

那么问题出在哪里？以下是正确版本（来自 §16.5）：

```
int main()
{
    Lines_window win(Point(100,100),600,400,"lines");
    return gui_main();
}
```

我们“忘记”给 Lines_window 命名为 win。由于我们实际上不需要这个名字，这似乎很合理，但编译器随后决定，既然我们没有使用该窗口，它可以立即销毁它。哎呀！那个窗口存在的时间大约只有毫秒级。难怪我们没注意到它。

另一个常见问题是将一个窗口完全放在另一个窗口之上。这显然（或者更确切地说，一点也不明显）看起来好像只有一个窗口。另一个窗口去哪了？我们可能会花大量时间在代码中寻找不存在的错误。如果将一个图形放在另一个图形之上，也会出现同样的问题。

最后——更糟糕的是——当我们使用 GUI 库时，异常并不总是像我们希望的那样工作。由于我们的代码由 GUI 库管理，我们抛出的异常可能永远无法到达我们的处理程序——库或操作系统可能会“捕获”它（也就是说，它们可能依赖于与 C++ 异常不同的错误处理机制，并且可能确实完全不了解 C++）。

调试过程中常见的问题包括：图形和小部件未显示，因为它们未被附加；对象行为异常，因为它们已超出作用域。考虑一下程序员如何将菜单中按钮的创建和附加提取出来：

```
// helper function for loading buttons into a menu
void load_disaster_menu(Menu& m)
{
    Point orig(0,0);
    Button b1(orig,0,0,"flood",cb_flood);
    Button b2(orig,0,0,"fire",cb_fire);
    // ...
    m.attach(b1);
    m.attach(b2);
    // ...
}

int main()
{
    // ...
    Menu disasters(Point(100,100),60,20,Menu::horizontal,"disasters");
    load_disaster_menu(disasters);
    win.attach(disasters);
    // ...
}
```

这行不通。所有这些按钮都是 load_disaster_menu 函数的局部变量，将它们附加到菜单也无法改变这一点。解释可以在 §18.5.4（不要返回指向局部变量的指针）中找到，局部变量的内存布局示例在 §8.5.8 中有所展示。故事的要点是，load_disaster_menu() 返回后，这些局部对象已被销毁，而 disasters 菜单引用的是不存在（已销毁）的对象。结果可能会出人意料，而且并不美观。解决方案是使用 new 创建的无名对象，而不是命名的局部对象：

```
// helper function for loading buttons into a menu
void load_disaster_menu(Menu& m)
{
    Point orig(0,0);
    m.attach(new Button(orig,0,0,"flood",cb_flood));
    m.attach(new Button(orig,0,0,"fire",cb_fire));
} // ...
```

正确的解决方案甚至比（太过常见的）错误更简单。

## 实践练习

- 1. 创建一个全新的项目，配置 FLTK 的链接器设置（如附录 D 所述）。
- 2. 使用 Graph_lib 的功能，输入 §16.5 中的线条绘制程序并使其运行。
- 3. 修改程序以使用 §16.7 中描述的弹出菜单并使其运行。
- 4. 修改程序以添加一个用于选择线条样式的第二个菜单并使其运行。

## 复习

- 1. 你为什么想要图形用户界面？
- 2. 你什么时候想要非图形用户界面？
- 3. 什么是软件层？
- 4. 你为什么想要对软件进行分层？
- 5. 从 C++ 与操作系统通信时，根本问题是什么？
- 6. 什么是回调？
- 7. 什么是小部件？
- 8. 小部件的另一个名称是什么？
- 9. 缩写 FLTK 代表什么？
- 10. 你如何发音 FLTK？
- 11. 你听说过哪些其他 GUI 工具包？
- 12. 哪些系统使用“小部件”术语，哪些更倾向于使用“控件”？
- 13. 小部件有哪些示例？
- 14. 你什么时候会使用输入框？
- 15. 存储在输入框中的值的类型是什么？
- 16. 你什么时候会使用按钮？
- 17. 你什么时候会使用菜单？
- 18. 什么是控制反转？
- 19. 调试 GUI 程序的基本策略是什么？
- 20. 为什么调试 GUI 程序比调试“使用流进行 I/O 的普通程序”更困难？

## 术语

- 按钮 对话框 可见/隐藏
- 回调 GUI 等待输入
- 控制台 I/O 菜单 等待循环
- 控件 软件层 小部件
- 控制反转 用户界面

## 课后习题

- 1. 创建一个 My_window，有点像 Simple_window，但它有两个按钮：next 和 quit。
- 2. 创建一个窗口（基于 My_window），包含一个 4x4 的方形按钮棋盘格。按下按钮时，按钮执行一个简单的操作，例如在输出框中打印其坐标，或变成稍微不同的颜色（直到按下另一个按钮）。

- 3. 将一个 Image 放在 Button 上方；按下按钮时移动两者。使用这个随机数生成器为“图像按钮”选择一个新位置：

```
int rint(int low, int high) { return low+rand()%(high-low); }
```

它返回范围 [low,high) 中的随机 int。

