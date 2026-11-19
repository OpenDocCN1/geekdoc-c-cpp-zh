

![](img/38091df2d0fa8b61e4b8117934be7c84_253_0.png)

图 6.29 向 CLineWidthDialog 添加成员变量

m_DialogWidth 将允许你选择其属性窗口，你应该能够注意到编辑控件 IDC_LineWidth 与变量 m_DialogWidth 关联。

### 6.5.4 函数 OnLinedialogLinewidth 的代码

至此，我们已创建了一个名为“线宽对话框”的对话框窗口。它是一个弹出式对话框窗口，当用户从菜单栏单击 LineDialog > LineWidth 时将出现。线宽对话框窗口包含一个编辑控件，用于接受我们要应用于当前图中实线的线宽调整。我们添加到类 CMenuDrawView 的成员变量 m_Width 预计将把此信息传递给视图类中的函数。CLineDialog 类中使用的成员变量 m_DialogWidth 表示用于对话框目的的线宽信息，并提供到线宽对话框窗口中编辑控件框的链接。

通过正确编写视图类的 OnLinedialogLinewidth 函数（我们已创建该函数），当单击 LineDialog > LineWidth 时，线宽对话框窗口将弹出。然后，当单击确定按钮时，用户在编辑框中插入的数字将更新绘图线宽。OnLinedialogLinewidth 所需的代码如表 6.11 所示。表 6.11 的第 06 行创建了一个 CLineWidthDialog 类的对象，我们简单地将其命名为 DialogWindow。第 07 行将其 m_DialogWidth 成员变量的值设置为 m_Width 的当前值（回想一下，最初 m_Width = 2）。第 08 行通过为 DialogWindow 对象调用 MFC 函数 DoModal 来实际触发线宽对话框窗口的显示。这会生成一个“模态”对话框窗口，即典型的对话框窗口——它需要你立即关注，操作程序将不会继续，直到你单击确定按钮以执行其操作或单击取消按钮以取消对话框。第 07 行设置的 m_DialogWidth 值最初被放置在窗口的编辑控件框中。在用户修改编辑框的内容以定义所需宽度并单击确定按钮后，窗口关闭。并且 if 语句的第 10 行将新的 m_Width 值设置为编辑框中 m_DialogWidth 的值。使用这个新线宽，第 12 行和第 13 行使用新宽度重新创建实线笔，第 14 行更新绘图。

### 表 6.11 MenuDrawView.cpp (Ver. 5.0) 中 OnLinedialogLinewidth 的清单

```
01 /* This is the Listing of OnLinedialogLinewidth */
02 void CMenuDrawView::OnLinedialogLinewidth()
03 {
04 // TODO: Add your command handler code here
05 CMenuDrawDoc* pDoc = GetDocument();
06 CLineWidthDialog DialogWindow;
07 DialogWindow.m_DialogWidth = m_Width;
08 if (DialogWindow.DoModal()==IDOK)
09 {
10 m_Width = DialogWindow.m_DialogWidth;
11 }
12 m_SolidPen.DeleteObject();
13 m_SolidPen.CreatePen(PS_SOLID, m_Width, m_Color);
14 pDoc->UpdateAllViews(NULL);
15 }
```

在构建和执行之前，还有一件最后的事情要做。应用程序向导已为类 CLineWidthDialog 创建了一个特殊的头文件。它位于 LineWidthDialog.h 中，并且必须可供函数 OnLinedialogLinewidth 使用。通过添加语句可以保证这一点：

```
#include "LineWidthDialog.h"
```

放在文件 MenuDrawView.cpp 顶部附近，并在其他 include 语句之后。如果在此调整后构建和执行，执行的程序将允许你通过单击 LineDialog > LineWidth 并输入所需的线宽值来更改线宽。如果你在修改过程中遇到任何困难，已完成的 MenuDraw 版本 5.0 可在 Chap06_5_MenuDraw 中找到。图 6.30 显示了我们上述修改过程后的 MenuDraw 程序。线宽对话框窗口与使用近似线宽绘制的简单线条图一起显示。作为修改过程的最后一步，你可能希望将帮助项目移动到菜单栏末尾，以获得标准外观。

![](img/38091df2d0fa8b61e4b8117934be7c84_255_0.png)

图 6.30 线宽为 10 像素的 MenuDraw 窗口

### 6.6 练习

- 1. 文件夹 Chap06_1_MenuDraw 中的项目 MenuDraw 版本 1.0 包含一个下拉菜单项（编辑 > 删除线条），用于删除最后绘制的线条。在编辑菜单栏项下的下拉菜单中添加一个新项。这个新的下拉项应标记为“撤销删除线条”，并应具有加速键 Ctrl+U。未经建议的右箭头键也应充当加速键。当然，还应提供描述性的状态栏提示。添加一个带有代码的适当事件处理程序，该代码将恢复用户可能之前删除的线条并自动更新绘图。你应该包括一些基本的错误保护。例如，你不希望恢复从未创建过的线条。

- 2. 文件夹 Chap06_3_MenuDraw 包含项目 MenuDraw 版本 3.0。该项目包含一个用于选择线条颜色的下拉菜单。将品红色作为下拉菜单项添加进去，以便可以选择。这对应于 RGB (255, 0, 255)。当然，应提供一个事件处理程序和一个信息性的状态栏提示。在适当的时候，下拉菜单中应激活一个复选标记。

- 3. 文件夹 Chap06_4_MenuDraw 中的项目 MenuDraw 版本 4.0 包含用于颜色选择的工具栏按钮。基于上述练习 2 中的下拉菜单添加，添加一个品红色工具栏按钮，该按钮链接到品红色下拉菜单项，并且当鼠标光标位于工具栏按钮上时还会显示合适的工具提示。

- 4. 上述练习 1 中讨论的对 MenuDraw 版本 1.0 的修改会生成一个包含删除和撤销删除项的下拉菜单。创建两个工具栏按钮来激活这两个命令。为按钮设计可以使用的简单图标。

- 5. 文件夹 Chap06_5_MenuDraw 中的项目 MenuDraw 版本 5.0 包含一个用于线条对话框的菜单栏项。其下拉菜单显示线宽并生成一个对话框窗口，允许调整实线宽度。向这个下拉菜单添加一个线条颜色项，以便单击 线条对话框 > 线条颜色 时生成一个带有三个标签清晰的编辑框的对话框窗口，允许单独指定线条颜色的 RGB 值。单击此对话框中的确定按钮后，应使用新线条颜色更新窗口。

- 6. 修改项目 MenuDraw 5.0，使“线条颜色”成为每条线条的属性，并且每条线条始终使用首次绘制时激活的线条颜色来绘制。当然，该项目应具有完整的 Windows 功能，以便在窗口最大化、最小化等时，绘制的线条图像能够适当地重新绘制。

- 7. 修改项目 MenuDraw 5.0，使其除了绘制线条外还能绘制圆形和矩形。创建一个带有下拉菜单的菜单栏项，以允许选择绘图模式。对于每个下拉菜单项，在状态栏提示中提供线条、圆形或矩形的基本绘图说明。创建工具栏按钮，以单击一次即可激活所需的绘图模式。还应该可以使用编辑菜单栏项下的删除操作删除最后绘制的线条、圆形或矩形。

## 与 Windows 工具的更多探险

在第 6 章中，我们开始创建具有我们作为 PC 用户所熟悉的 Windows 程序外观和感觉的程序。本章继续探索 Microsoft Foundation Classes 中的 Windows 工具，这些工具可用于开发功能齐全的 Windows 程序。

我们首先回到第 5 章中的一个早期项目，即第 5.6 节的 SimpleDrawSnap 项目。我们现在将把项目名称更改为 SnapDraw，以表明在本章对其进行修改的过程中，它将不再显得那么“简单”。新的 SnapDraw 项目已作为多文档项目创建，以便它可以处理多个窗口，通常每个打开的文档对应一个窗口。总体而言，本章的一般格式遵循第 6 章的模式。我们将把 SnapDraw 项目从其 0.0 版本形式经过一系列修订。对于每次修订，我们将详细描述所做的更改，包括你自行从一个版本转到另一个版本所需的所有指针和单击操作。在推进过程中，将考虑为 SnapDraw 程序增加几项新功能。这些包括：自定义图标以表示 SnapDraw 及其文件、创建和使用包含多个编辑框的对话框窗口、捕获当前对话框窗口大小及其在图形编程中的应用、使用单选按钮控制程序功能、开发文本文件格式作为替代输出格式，以及在多文档格式中执行绘图操作。

