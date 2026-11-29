
DS_CENTERMOUSE：我们已描述了如何根据所使用的坐标系统和 DS_CENTER 样式控制对话框弹出时的位置。或者，如果您希望根据用户鼠标光标的位置显示对话框，请将其 Center Mouse 属性设置为 True 或选中。在这种情况下，当对话框弹出时，它会查找鼠标指针并定位自身，使鼠标光标位于对话框的中间中心。此功能也可以通过添加 DS_CENTERMOUSE 样式来应用。

字体：要显示其控件，对话框使用名为 MS Shell Dlg 的预定义字体。要在设计时更改它，如果您使用的是 MSVC 6，请单击“属性”窗口“常规”属性页中的“字体”按钮。在 MSVC 7 中，您可以单击“字体(大小)”字段的省略号按钮。字体特性通过 DS_SHELLFONT、DS_SETFONT 和 DS_FIXEDSYS 样式进行管理。资源文件中指定常规字体的部分以 FONT 关键字开头：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
CAPTION "School Survey – For Teachers Only"
FONT
```

FONT 关键字后面跟随使用以下语法的字体特性：

FONT size, name, weight, italic, charset

示例如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
CAPTION "School Survey – For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
```

如果您想以编程方式管理 MFC 应用程序对话框上控件的字体、权重和颜色，则必须以编程方式执行此操作。

## 实践学习：使用对话框属性

- 1. 在“属性”窗口中，单击“边框”组合框的箭头并选择“调整大小”
- 2. 单击“居中”复选框或将其设置为 True

## 12.1.7 对话框的扩展窗口样式

Windows 扩展样式用于改善应用程序中对话框的外观或角色。要在资源文件中使用这些样式，请以 EXSTYLE 关键字开始新行：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
EXSTYLE
CAPTION "School Survey – For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
```

WS_EX_TOOLWINDOW：工具窗口是一个主要用于浮动（如工具栏）或附加到另一个窗口框架上的父对象。它有一个显示其标题的短标题栏。它既不能最小化也不能最大化，但可以配备上下文系统菜单：

![](img/8d750926e7c1e0d6ded8725292a4384d_356_0.png)

要创建工具窗口，在设计对话框时，选中“工具窗口”复选框或将其设置为 True。也可以通过添加 WS_EX_TOOLWINDOW 扩展样式来应用：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
EXSTYLE WS_EX_TOOLWINDOW
CAPTION "School Survey - For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
```

如果您希望用户能够通过拖动边框或角来调整工具窗口的大小，请在设计时将其 Border 值设置为 Resizing，或使用 WS_THICKFRAME 样式创建它。如果您不希望用户能够调整工具窗口的大小，请在设计时将其 Border 设置为 Thin 或 Dialog Frame。在资源文件中，您也可以通过使用 WS_CAPTION 和 WS_SYSMENU 样式创建它来实现此操作：

```
INT WINAPI WinMain(HINSTANCE hInstance, HINSTANCE hPrevInstance,
LPSTR lpCmdLine, int nCmdShow)
{
    HWND    hWnd;
    MSG     Msg;
    WNDCLASSEX WndClsEx;

    ...

    RegisterClassEx(&WndClsEx);

    hWnd = CreateWindowEx(WS_EX_TOOLWINDOW,
                          ClsName,
                          WndName,
                          WS_CAPTION | WS_SYSMENU,
                          ...
                          );
}
```

WS_EX_APPWINDOW：如前所述，没有系统最小化按钮的窗口无法最小化。工具窗口也是如此。此外，默认情况下，工具窗口不会在任务栏上显示按钮。如果您创建的窗口将依赖于主窗口（例如框架），则应保留该默认设置。如果出于任何原因您希望为工具窗口在任务栏上显示按钮，请添加 WS_EX_APPWINDOW 扩展样式。

WS_EX_TOPMOST：如果您希望窗口始终位于另一个或其他窗口之上，您有两种选择。如果您创建的窗口（例如对话框）正在添加到基于框架或基于窗体的应用程序中，并且您希望该窗口始终位于其父窗口之上，请向其添加 WS_VISIBLE 样式，并使用 ShowWindow(SW_SHOW) 显示它。如果您希望窗口无论其应用程序如何，始终位于所有其他窗口之上，请向其添加 WS_EX_TOPMOST 扩展样式。

WS_EX_CLIENTEDGE：当窗口主体相对于其边框下沉时，窗口看起来是凹陷的。要在设计时创建具有凹陷主体的对话框，请选中其“客户端边框”复选框或将其设置为 True：

![](img/8d750926e7c1e0d6ded8725292a4384d_357_0.png)

这等同于应用 WS_EX_CLIENTEDGE 样式

WS_EX_WINDOWEDGE：窗口可以有一个相对于其边框看起来凸起的内部主体。可以通过添加 WS_EX_WINDOWEDGE 样式来创建此类窗口。

WS_EX_STATICEDGE：要在设计时创建带有三维细边框的窗口，请选中其“静态边框”复选框或将其设置为 True。这与添加 WS_EX_STATICEDGE 相同

WS_EX_PALETTEWINDOW：要创建具有凸起边框且始终位于其他窗口之上的对话框（这相当于组合 WS_EX_WINDOWEDGE 和 WS_EX_TOPMOST 样式），请在资源文件中将 WS_EX_PALETTEWINDOW 值添加到 EXSTYLE 行

WS_EX_OVERLAPPEDWINDOW：当窗口呈现下沉边和凸起边的组合时，称为重叠窗口。此类窗口可以通过组合 WS_EX_CLIENTEDGE 和 WS_EX_WINDOWEDGE 样式，或使用 WS_EX_OVERLAPPEDWINDOW 来创建。

WS_EX_ACCEPTFILES：如果您创建的对话框将接受从另一个窗口拖放的文件，请在设计时选中“接受文件”复选框或将其设置为 True。您也可以在资源文件中通过添加 WS_EX_ACCEPTFILES 扩展样式来实现此操作。

## 实践学习：创建最顶层窗口

- 1. 要创建带有细边框的对话框，请选中其 **静态边框** 复选框或将其设置为 True
- 2. 要指示此对话框可以接受拖放的文件，请选中其 **接受文件** 复选框或将其设置为 True

## 12.1.8 创建对话框资源文件

如前所述，对话框除了其创建用于承载的控件外，一无是处。控件列在以 **BEGIN** 关键字开始、以 **END** 关键字结束的部分中。示例如下：

```
IDD_SCHOOL_SURVEY DIALOGEX 0, 0, 340, 268
STYLE WS_CAPTION | WS_SYSMENU | WS_POPUP | DS_MODALFRAME
EXSTYLE WS_EX_TOOLWINDOW
CAPTION "School Survey - For Teachers Only"
FONT 8, "MS Shell Dlg", 400, 0, 0x1
BEGIN
END
```

如果您设计了对话框以及应用程序的第一个对象，则必须在使用前保存它。即使您决定手动将对话框作为文本文件创建，也必须在使用前保存它。在这两种情况下，无论是保存设计的对话框还是文本文件，保存操作都会生成资源文件。该文件应具有 .rc 扩展名。

如果资源文件使用了一些标识符（这是您应用程序中大多数或所有控件的情况），则必须在头文件中列出它们。此文件传统上称为 Resource.h 或 resource.h。每个标识符必须使用以下语法列出：

```
#define Identifier Constant
```

保存资源文件时，Visual C++ 会自动创建资源头文件并将其命名为 resource.h。

保存资源文件后，它仍被视为应用程序外部的文件。如果您使用的是 MSVC 6，必须将其添加到项目中。添加到项目后，您可以继续处理对话框，添加、删除或操作控件。完成这些操作后，如果保存资源，Visual C++ 会自动在资源文件和资源头文件中进行相应更改。

## 实践学习：保存资源文件

- 1. 如果您使用的是 MSVC 7，在“标准”工具栏上单击“全部保存”按钮。如果您使用的是 MSVC 6：
- a. 要保存对话框，请单击包含对话框的窗口的系统“关闭”按钮。
- b. 这将显示一个带有树形视图的窗口，该视图以 Script1 开始。也请关闭其窗口。
