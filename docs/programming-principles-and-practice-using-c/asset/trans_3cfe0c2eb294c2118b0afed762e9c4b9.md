

## D.3 Installing FLTK

遵循我们的说明时，你遇到的主要问题很可能是以下两种之一：自我们编写和测试这些说明以来，某些东西已经发生了变化（这种事会发生），或者术语对你来说很陌生（对此我们无能为力；抱歉）。在后一种情况下，找朋友帮忙翻译。

- 1. 解压下载的文件并打开主文件夹 fltk-1.1.?。在 Visual C++ 文件夹（例如 vc2005 或 vcnet）中，打开 fltk.dsw。如果询问是否更新旧项目文件，选择全部是。

- 2. 从生成菜单中，选择生成解决方案。这可能需要几分钟。源代码正在编译为静态链接库，因此你在创建新项目时不必重新编译 FLTK 源代码。进程完成后，关闭 Visual Studio。

- 3. 从主 FLTK 目录打开 lib 文件夹。复制（不要只移动/拖动）除了 README.lib 之外的所有 .lib 文件（应该有七个）到 C:\Program Files\Microsoft Visual Studio\Vc\lib。

- 4. 返回 FLTK 主目录，将 FL 文件夹复制到 C:\Program Files\Microsoft Visual Studio\Vc\include。

专家会告诉你，比将文件复制到 C:\Program Files\Microsoft Visual Studio\Vc\lib 和 C:\Program Files\Microsoft Visual Studio\Vc\include 更好的安装方式。他们说得对，但我们并不想让你成为 VS 专家。如果专家坚持，就让他们负责向你展示更好的替代方案。

## D.4 Using FLTK in Visual Studio

- 1. 在 Visual Studio 中创建新项目，与常规流程有一处更改：选择项目类型时，创建“Win32 项目”而不是“控制台应用程序”。请务必创建“空项目”；否则，某个“软件向导”会向你的项目添加大量你不太可能需要或理解的内容。

- 2. 在 Visual Studio 中，从主（顶部）菜单选择“项目”，然后从下拉菜单中选择“属性”。

- 3. 在“属性”对话框中，在左侧菜单中单击“链接器”文件夹。这将展开一个子菜单。在此子菜单中，单击“输入”。在右侧的“附加依赖项”文本字段中，输入以下文本：fltkd.lib wsock32.lib comctl32.lib fltkjpeg.lib fltkimages.lib [以下步骤可能不必要，因为它现在是默认设置。] 在“忽略特定库”文本字段中，输入以下文本：libcd.lib

- 4. [此步骤可能不必要，因为 /MDd 现在是默认设置。] 在同一“属性”窗口的左侧菜单中，单击 C/C++ 以展开另一个子菜单。单击 **代码生成** 子菜单项。在右侧菜单中，将 **运行库** 下拉列表更改为 **多线程调试 DLL (/MDd)**。单击“确定”关闭“属性”窗口。

## D.5 Testing if it all worked

在你新创建的项目中创建一个新的 .cpp 文件并输入以下代码。它应该可以无问题地编译。

```
#include <FL/Fl.H>
#include <FL/Fl_Box.h>
#include <FL/Fl_Window.h>

int main()
{
    Fl_Window window(200, 200, "Window title");
    Fl_Box box(0,0,200,200,"Hey, I mean, Hello, World!");
    window.show();
    return Fl::run();
}
```

如果不起作用：

- * "编译器错误，指出找不到 .lib 文件": 你的问题很可能出在安装部分。请注意步骤 3，该步骤涉及将链接库 (.lib) 文件放在编译器容易找到的位置。

- * "编译器错误，指出无法打开 .h 文件": 你的问题很可能出在安装部分。请注意步骤 4，该步骤涉及将头文件 (.h) 放在编译器容易找到的位置。

- * "链接器错误，涉及未解析的外部符号": 你的问题很可能出在项目部分。

如果这没有帮助，找个朋友问问。

## GUI Implementation

> "当你最终理解
> 你在做什么时，
> 事情就会顺利。"
> —比尔·费尔班克

本附录介绍回调、Window、Widget 和 Vector_ref 的实现细节。在第 16 章中，我们无法假设读者具备更完整解释所需的指针和强制转换知识，因此将该解释放到了本附录中。

- E.1 回调实现
- E.2 Widget 实现
- E.3 Window 实现
- E.4 Vector_ref
- E.5 示例：操作 Widgets

### E.1 Callback implementation

我们是这样实现回调的：

```
void Simple_window::cb_next(Address, Address addr)
// call Simple_window::next() for the window located at pw
{
    reference_to<Simple_window>(addr).next();
}
```

一旦你理解了第 17 章，很明显 Address 必须是 void*。当然，reference_to<Simple_window>(addr) 必须以某种方式从名为 addr 的 void* 创建对 Simple_window 的引用。但是，除非你有之前的编程经验，在阅读第 17 章之前，这其中没有什么“很明显”或“当然”的，所以让我们详细看看地址的使用。

如 §A.17 所述，C++ 提供了一种为类型命名的方法。例如：

```
typedef void* Address; // Address is a synonym for void*
```

这意味着现在可以使用 Address 这个名称来代替 void*。在这里，我们使用 Address 来强调传递的是一个地址，同时也隐藏了 void* 是指向我们不知道其类型的对象的指针类型的名称这一事实。

因此 cb_next() 接收一个名为 addr 的 void* 作为参数，并——以某种方式——立即将其转换为 Simple_window&：

```
reference_to<Simple_window>(addr)
```

reference_to 是一个模板函数（§A.13）：

```
template<class W> W& reference_to(Address pw)
// treat an address as a reference to a W
{
    return *static_cast<W*>(pw);
}
```

在这里，我们使用模板函数编写了一个操作，该操作充当从 `void*` 到 `Simple_window`& 的强制转换。类型转换 `static_cast` 在 §17.8 中有描述。

编译器无法验证 `addr` 指向 `Simple_window` 这一断言，但语言规则要求编译器在这里信任程序员。幸运的是，我们是正确的。我们知道我们是正确的，因为 FLTK 正在将我们给它的指针返回给我们。既然在将指针给 FLTK 时我们知道了指针的类型，我们就可以使用 `reference_to` 将其“取回来”。这在系统的底层是混乱的、未经检查的，而且并不罕见。

一旦我们有了对 `Simple_window` 的引用，就可以使用它来调用 `Simple_window` 的成员函数。例如（§16.3）：

```
void Simple_window::cb_next(Address, Address pw)
// call Simple_window::next() for the window located at pw
{
    reference_to<Simple_window>(pw).next();
}
```

我们使用这个混乱的回调函数 `cb_next()` 只是为了根据需要调整类型，以便调用一个非常普通的成员函数 `next()`。

### E.2 Widget implementation

我们的 `Widget` 接口类如下所示：

```
class Widget {
    // Widget is a handle to a FL_widget -- it is "not" a FL_widget
    // we try to keep our interface classes at arm's length from FLTK
    public:
        Widget(Point xy, int w, int h, const string& s, Callback cb)
            :loc(xy), width(w), height(h), label(s), do_it(cb)
        {
        }

        virtual ~Widget() { } // destructor

        virtual void move(int dx, int dy)
        { hide(); pw->position(loc.x+=dx, loc.y+=dy); show(); }

        virtual void hide() { pw->hide(); }
        virtual void show() { pw->show(); }

        virtual void attach(Window&) = 0; // each Widget defines at least
                                             // one action for a window

    Point loc;
    int width;
    int height;
    string label;
    Callback do_it;

    protected:
        Window* own;      // every Widget belongs to a Window
        FL_Widget* pw;    // a Widget "knows" its FL_Widget
};
```

请注意，我们的 Widget 会跟踪其 FLTK 小部件及其关联的 Window。请注意，我们需要指针来做到这一点，因为 Widget 在其生命周期内可以关联到不同的 Window。引用或命名对象不足以做到这一点。（为什么？）

它有一个位置（loc，一个矩形形状，即宽度和高度）和一个标签。有趣的地方在于，它还有一个回调函数（do_it）——它将 Widget 在屏幕上的图像与我们的一段代码连接起来。操作（move()、show()、hide() 和 attach()）的含义应该是显而易见的。

Widget 看起来像是“半成品”。它被设计为一个实现类，用户不应该经常看到它。它是重新设计的一个很好候选者。我们对所有这些公共数据成员表示怀疑，而“显而易见”的操作通常需要重新审查，以发现未预料到的微妙之处。

Widget 具有虚函数，可以用作基类，因此它有一个虚析构函数（§17.5.2）。

### E.3 Window implementation

什么时候使用指针，什么时候使用引用？我们在 §8.5.6 中探讨这个一般问题。在这里，我们只注意到一些程序员喜欢指针，并且当我们想要在程序的不同时间指向不同对象时，我们需要指针。

到目前为止，我们尚未展示我们图形和 GUI 库中的一个核心类 Window。最重要的原因是它使用指针，而且

