

单选按钮（或复选框）组会被框起来以突出显示该组。通过在对组中第一个元素进行指定时使用特殊格式，你可以为该框设置标题，如下所示：

```
<*item hint*title*#Box hint*Label:type>
```

如果你希望拥有框标题但不想使用任何提示（hint），可以省略提示，留下以下格式说明符：

```
<**title*#label:type>
```

此时，让我们看一个使用 AskUsingForm_c 构建的对话框示例。图 17-6 展示了一个我们将在讨论中反复提及的对话框。

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_365_0.png)

图 17-6：AskUsingForm_c 对话框示例

用于创建 AskUsingForm_c 对话框的格式字符串由指定所需对话框各个方面的独立行组成。除了表单字段说明符外，格式字符串还可以包含在结果对话框中逐字显示的静态文本。最后，格式字符串可以包含一个对话框标题（其后必须跟随两个回车符）以及一个或多个行为指令（例如 STARTITEM，它指定对话框首次显示时初始激活的表单字段索引）。用于创建图 17-6 中对话框的格式字符串如下所示：

```c
char *dialog =
    "STARTITEM 0\n"          //第一个项目获得输入焦点
    "This is the title\n\n"  //后跟2个换行符
    "This is static text\n"
    "<String:A:32:32::>\n"   //一个ASCII输入字段，需要 char[MAXSTR]
    "<Decimal:10:10:10::>\n" //一个十进制输入字段，sval_t*
    "<#No Leading 0<Hex:R:8:10::>\n"  //一个带提示的十六进制输入字段，uval_t*
    "<Button::>::>\n"          //一个无代码的按钮字段，formCb_t
    "<##Radio Buttons##Radio 1:R>\n" //一个带框标题的单选按钮
    "<Radio 2:R>\n"                    //组中的最后一个单选按钮
                                       //ushort * 选中的单选按钮数量
    "<#Check Boxes#Check 1:C>\n"       //一个带框标题的复选框字段
    "<Check 2:C>\n";                   //组中的最后一个复选框
                                       //ushort * 复选框的位掩码
```

通过将对话框规格说明格式化为每行一个元素，我们试图使每个字段说明符与其在图 17-6 中对应字段的映射更容易实现。你可能注意到，在图 17-6 中，所有文本和数字输入字段都显示为下拉列表控件。为了节省你的时间，IDA 会用最近输入的、与关联输入字段类型匹配的值填充每个列表。以下插件代码可用于显示示例对话框并处理任何结果：

```cpp
void idaapi button_func(TView *fields[], int code) {
    msg("The button was pressed!\n");
}

void idaapi run(int arg) {
    char input[MAXSTR];
    sval_t dec = 0;
    uval_t hex = 0xdeadbeef;
    ushort radio = 1;        //初始选择按钮1
    ushort checkmask = 3;    //初始选择两个复选框
    qstrncpy(input, "initial value", sizeof(input));
    if (AskUsingForm_c(dialog, input, &dec, &hex,
                       button_func, &radio, &checkmask) == 1) {
        msg("The input string was: %s\n", input);
        msg("Decimal: %d, Hex %x\n", dec, hex);
        msg("Radio button %d is selected\n", radio);
        for (int n = 0; checkmask; n++) {
            if (checkmask & 1) {
                msg("Checkbox %d is checked\n", n);
            }
            checkmask >>= 1;
        }
    }
}
```

请注意，在处理单选按钮和复选框结果时，每个组中的第一个按钮被视为零号按钮。AskUsingForm_c 函数为设计插件的用户界面元素提供了相当大的功能。这里的示例涉及了此函数的许多功能，但更多的详细信息在 kernwin.hpp 中有说明。请参见此文件以获取有关 AskUsingForm_c 函数及其功能的更多信息。

## Windows 专用用户界面——生成技术

许多开发者都在为创建插件用户界面的问题而挣扎。面向 IDA Windows 专用 GUI 版本 (idag.exe) 的插件可以使用整个 Windows 图形 API。来自 Tenable Security 的 mIDA^3 插件的作者开发了一种替代方法，用于创建 mIDA 插件中使用的 MDI^4 客户窗口。在 IDA 支持论坛上可以找到一篇关于 mIDA 开发者面临的挑战的长线程^5。该线程还包含演示其解决方案的示例代码。

ida-x86emu^6 插件在用户界面方面采取了略有不同的方法。此插件依赖于这样一个事实：可以使用以下 SDK 代码获取 IDA 主窗口的句柄：

```
HWND mainWindow = (HWND)callui(ui_get_hwnd).vptr;
```

使用主 IDA 窗口作为父窗口，ida-x86emu 目前不尝试集成到 IDA 工作区中。插件的所有对话框接口都是使用 Windows 资源编辑器生成的，所有用户交互都是通过对 Windows API 函数的直接调用处理的。使用图形对话框编辑器结合对原生 Windows API 函数的直接调用，在增加复杂性和处理 Windows 消息以及使用低级接口函数所需额外知识成本的情况下，提供了最强大的用户界面生成功能。

## 使用 Qt 生成用户界面

在 IDA 6.0 中引入的 Qt 用户界面为插件开发者提供了创建具有复杂用户界面插件的机会，这些界面可在所有 IDA 平台上使用。Hex-Rays 的 Daniel Pistelli^7 在 Hex-Rays 博客上的一篇博文^8 中讨论了在插件中使用 Qt 的一些要求。在本节中，我们将重申 Daniel 提出的一些重要观点，并指出一些额外的有用信息。

如果你希望在插件中使用任何 Qt 功能，你必须从正确配置 Qt 开发环境开始。IDA 6.1 附带了 Qt 4.7.2 库的自带版本.^9 当 Hex-Rays 构建其 Qt 库时，它将这些库包装在一个名为 Qt 的 C++ 命名空间中。要配置你的开发环境，请从 Nokia 获取相应的 Qt 源代码。Windows 版本的 idaq 是使用 Visual Studio 2008 构建的，^10 Linux 和 OS X 版本使用 g++。Windows 的相应源代码可以在这里找到：

```
ftp://ftp.qt.nokia.com/qt/source/qt-win-opensource-4.7.2-vs2008.exe
```

- 3. 参见 http://gi.tenablesecurity.com/tenable/mida.php。
- 4. Windows 多文档接口 (MDI) 允许在单个容器窗口中包含多个子（客户）窗口。
- 5. 参见 http://www.hex-rays.com/forum/viewtopic.php?f=8&t=1660&p=6752。
- 6. 参见 http://www.idaook.com/ida-x86emu。
- 7. Daniel 领导了 Hex-Rays 将 IDA 的 GUI 迁移到 Qt 的工作。
- 8. 参见 http://www.hexblog.com/?p=250。
- 9. IDA 6.0 使用了 Qt 4.6.3。
- 10. 因此，如果你在 Windows 上构建与 Qt 相关的插件，你必须使用 Visual Studio 来构建你的插件。

Linux 和 OS X 的源代码可以在这里找到：

ftp://ftp.qt.nokia.com/qt/source/qt-everywhere-opensource-src-4.7.2.tar.gz

参见 Daniel 的博文以获取配置源代码的具体命令。正确配置的关键是以下命令行参数：

```
-qtnamespace QT
```

此参数导致 Qt 源代码被包装在 Qt 命名空间中。为了在 Windows 上构建任何与 Qt 相关的插件，你需要为你在插件中使用的每个 Qt 库链接库（.lib 文件）。虽然 IDA 附带了许多 Qt 的动态链接库（参见 <IDADIR> 以获取完整列表），但 SDK 附带的 Windows Qt 链接库数量非常有限（特别是 QtCore4 和 QtGui），可以在 <SDKDIR>/lib/x86_win_qt 中找到。如果你需要额外的链接库，你需要链接到你从 Qt 源代码自行构建的库。在 Linux 和 OS X 上，你可以直接与随 IDA 附带的 Qt 库进行链接。在 Linux 上，这些可以在 <IDADIR> 中找到；在 OS X 上，这些可以在 <IDADIR>/idaq.app/Contents/Frameworks 中找到。请注意，链接不随 IDA 附带的 Qt 库会使你的插件可移植性稍差，除非你也随插件分发这些库。

在配置你的 Qt 插件项目时，请确保你的 *qmake* 项目文件包含以下配置指令：

```
QT_NAMESPACE = QT
```

IDA 在 SDK 中定义了许多用于更安全字符串处理的函数。其中包括 `qstrlen` 和 `qsprintf` 等函数，它们长期以来都是 SDK 的一部分。由于转向基于 Qt 的 GUI，这导致了一些问题，因为 Qt 也定义了几个与 IDA 提供的函数同名的函数。IDA 的函数位于全局命名空间中，而 Qt 的函数位于 Qt 命名空间中。可以显式引用全局命名空间来调用 IDA 版本的此类函数，如下所示：

```
unsigned int len = ::qstrlen(myString);
```

如果你需要为你在插件中创建的小部件指定父小部件，以下语句将获取 *idaq* 顶层应用窗口的指针：

```
QWidget *mainWindow = QApplication::activeWindow();
```

这调用了 Qt 的 `QApplication` 类中的静态方法，该方法返回任何 Qt 应用程序中唯一的 `QApplication` 对象的小部件指针。

有关配置插件以使用 Qt 的更多信息，请参见 Daniel 的博文。此外，随 IDA SDK 提供的 `qwindow` 插件示例提供了一个使用 Qt 的插件示例。具体来说

