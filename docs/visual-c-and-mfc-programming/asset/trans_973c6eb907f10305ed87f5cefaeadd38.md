

![](img/8d750926e7c1e0d6ded8725292a4384d_77_0.png)

- 17. 继续使用线条工具和白色，按如下绘制新的白色线条：

![](img/8d750926e7c1e0d6ded8725292a4384d_77_1.png)

- 18. 在图像编辑器工具栏上，单击填充工具按钮。

- 19. 使用白色、红色和蓝色，按如下填充图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_77_2.png)

- 20. 要创建较小的等效图标，在主菜单上，单击 图像 -> 新建图像类型...

- 21. 确保已选中 16x16, 16 Colors，然后单击确定。

- 22. 使用上述相同方法，按如下设计图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_78_0.png)

- 23. 要保存图标，请单击显示图标的窗口的系统关闭按钮 [X]

- 24. 按如下修改 Exercise.cpp 文件：

```cpp
#include <afxwin.h>
#include "ResourceDlg.h"

class CResApp : public CWinApp
{
public:
    BOOL InitInstance();
};

class CResFrame : public CFrameWnd
{
public:
    CResFrame()
    {
        Create(NULL, "Resources Fundamentals");
    }
};

BOOL CResApp::InitInstance()
{
    m_pMainWnd = new CResFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CResApp theApp;
```

- 25. 测试应用程序：

![](img/8d750926e7c1e0d6ded8725292a4384d_78_1.png)

- 26. 关闭窗口并返回到 MSVC

- 27. 创建另一个标识为 IDI_APP_ICO 的图标，并按如下设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_79_0.png)

- 28. 保存全部

## 3.3 菜单基础

### 3.3.1 概述

菜单是用户可以在应用程序上执行的操作列表。列表中的每个项主要是一行上的一个单词或一组单词。不同的菜单项出于不同原因而使用。例如，某些菜单项仅显示一个单词或一组单词。其他一些项显示一个复选标记。这表示该项切换对象的可用性或消失。

当菜单项仅用于导向子菜单时，这样的菜单项称为弹出菜单。弹出菜单有两种类型。如果菜单显示在窗口顶部（即标题栏下方的菜单类型），则顶部的单词（代表菜单类别）是弹出菜单。如果菜单项右侧带有一个箭头（例如“添加项目 >”），这意味着该菜单项有子菜单，那么这样的菜单项也是弹出菜单。弹出菜单仅用于表示子菜单。单击它们不会产生固有操作，除非放置在顶部时，这些菜单项允许打开子菜单。

要创建属于一组的菜单，菜单项之间用一条称为分隔符的水平线分隔。在 MSVC 6 和 MSVC 7 中，分隔符的创建方式不同。

大多数应用程序中有两种主要类型的菜单：主菜单和弹出菜单。

### 3.3.2 主菜单

当菜单承载了用户可以在应用程序上执行的大部分或全部操作时，它被视为主菜单。此类菜单位于其使用所在主窗口的顶部区域。主菜单分为项目类别，每个类别由一个单词表示。以下是一个示例：

文件 编辑 视图 收藏夹 工具 帮助

在 Visual Studio IDE 中，菜单类别包括文件、编辑、视图、项目等。要使用菜单，用户首先单击顶部显示的单词之一。单击后，菜单会展开并显示属于该类别的项目列表。以下是一个示例，其中单击了 WordPerfect 的“视图”菜单并将其展开：

![](img/8d750926e7c1e0d6ded8725292a4384d_80_0.png)

菜单的组织没有严格规则，只有建议。例如，与文件处理相关的操作（如创建新文件、打开现有文件、保存文件、打印打开的文件或关闭文件）通常位于名为“文件”的类别下。同样，与查看事物相关的操作可以列在“视图”菜单下。

### 3.3.3 主菜单设计

创建主菜单有两种方法。你可以使用 Win32 方法，即创建或打开 .rc 文件并按如下创建一个部分：

```
IDR MAINFRAME MENU
BEGIN
    POPUP "&File"
    BEGIN
        MENUITEM "&New",			 IDM_FILENEW
        MENUITEM "&Open",		 IDM_FILEOPEN
        MENUITEM SEPARATOR
        MENUITEM "E&xit",		 IDM_FILEEXIT
    END
    POPUP "&Help"
    BEGIN
        MENUITEM "&About",		 IDM_HELPABOUT
    END
END
```

如果手动创建文件，还必须记得创建或编辑 resource.h 文件，以便为每个菜单指定标识符。另一种方法（我们将采用的方法）是在 Visual Studio 中“可视化”地创建菜单。这样做时，IDE 会在添加和删除项时自动更新 resource.h。

要创建菜单，首先添加类型为 Menu 的资源。要创建显示在主菜单顶部的弹出菜单，请单击顶部项，并在“属性”窗口的“标题”字段中键入所需字符串。此类弹出菜单项不会使用特定标识符。

要创建菜单项，请单击弹出菜单下方的行，提供标识符和标题。弹出菜单的箭头现成可用，你可以使用或忽略它。

## 实践学习：创建主菜单

- 1. 在主菜单上，单击 项目 -> 添加资源...

- 2. 在“添加资源”对话框中，双击“菜单”

- 3. 在资源视图中，单击 IDR_MENU1 将其选中，并将其标识符更改为 IDR_MENU_RES

- 4. 在主窗口中，单击顶部框（在 MSVC .Net 中，它显示“键入此处”），键入 Family 并按 Enter

- 5. 单击 Family 下方的项。键入 Father 并按 Enter

- 6. 键入 Mother 并按 Enter

![](img/8d750926e7c1e0d6ded8725292a4384d_81_0.png)

- 7. 要添加分隔符，请单击 mother 下方的项，键入 - 并按 Enter

- 8. 按如下完成菜单（记得添加下方分隔符）：

![](img/8d750926e7c1e0d6ded8725292a4384d_81_1.png)

- 9. 要移动 Grand-Child 项并将其定位到下方分隔符下，请单击并按住 Grand-Child 上的鼠标，然后向下拖动，直到选择处于所需位置：

![](img/8d750926e7c1e0d6ded8725292a4384d_82_0.png)

- 10. 释放鼠标。

- 11. 要创建另一个主菜单项，请单击 Family 右侧的框，键入 Category 并按 Enter

- 12. 单击 Category 下方的项，键入 Parent 并按 Enter。

- 13. 键入 Child 并按 Enter

- 14. 要移动 Category 菜单并将其定位到 Family 的左侧，请单击并向左拖动 Category

![](img/8d750926e7c1e0d6ded8725292a4384d_82_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_82_2.png)

- 15. 当它定位到 Family 左侧时，释放鼠标。注意弹出菜单及其子菜单已移动。

- 16. 要创建新主菜单项，请单击 Family 右侧的框，键入 Job Functions 并按 Enter

- 17. 单击 Job Functions 下方的框，键入 Level

- 18. 在 Level 仍被选中的情况下，单击 Level 右侧的框

- 19. 键入 Executive 并按 Enter

- 20. 按如下完成弹出菜单：

![](img/8d750926e7c1e0d6ded8725292a4384d_83_0.png)

### 图 46：简单菜单

- 21. 要使用新菜单，请打开 Exercise.cpp 文件并按如下更改 CFrameWnd::Create() 方法：

```cpp
#include <afxwin.h>
#include "resource.h"

class CResApp : public CWinApp
{
public:
    BOOL InitInstance();
};

class CResFrame : public CFrameWnd
{
public:
    CResFrame()
    {
        Create(NULL, "Resources Fundamentals",
            WS_OVERLAPPEDWINDOW, CRect(200, 120, 640, 400),
            NULL,
            MAKEINTRESOURCE(IDR_MENU_RES));
    }
};

BOOL CResApp::InitInstance()
{
    m_pMainWnd = new CResFrame;
    m_pMainWnd->ShowWindow(SW_SHOW);
    m_pMainWnd->UpdateWindow();

    return TRUE;
}

CResApp theApp;
```

- 22. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_84_0.png)

- 23. 关闭窗口并返回到 MSVC

## 3.4 工具栏

### 3.4.1 概述

工具栏是一种 Windows 控件，允许用户通过单击按钮而不是使用菜单来在窗体上执行某些操作。工具栏提供一组方便的按钮，通过将最易访问的操作作为按钮来简化用户的工作，这样，用户无需执行多个步骤来访问菜单，工具栏上的按钮就可以将此类常见操作更贴近用户。

工具栏通常显示在主菜单下方。它们可以配备按钮，但有时其按钮或某些按钮带有标题。工具栏还可以配备其他类型的控件

### 3.4.2 创建工具栏

要创建工具栏，请从“添加资源”对话框中单击“工具栏”，然后单击“新建”。

工具栏只是一个容器，本身不提供太多功能。要使工具栏高效，你应该为其配备必要的控件。

工具栏上最常用的控件是按钮。添加新工具栏后，它配备了一个灰色按钮。你可以随意开始设计该按钮。一旦开始设计按钮，就会添加一个新按钮。你可以继续设计按钮，直到获得所需数量的按钮。如果设计了按钮但不再需要它，要删除它，请将其从工具栏拖开。两个按钮之间的空间称为分隔符。要在两个按钮之间插入分隔符，请将其中一个稍微拖开。

### 3.5 加速键

