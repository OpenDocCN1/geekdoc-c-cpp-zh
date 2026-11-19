

在单击“删除行”菜单项时调用。在图 6.12 中，我们选择了 CMenuDrawView 以将此用户交互函数保留在视图类中（将其放在文档类中是另一种选择）。函数处理程序名称框显示默认名称 OnEditUndo，如果需要可以更改。我们将通过单击“添加并编辑”按钮接受默认名称和其他设置。这将关闭“事件处理程序向导”窗口并直接移动到新的 OnEditUndo 函数，该函数已成为类 CMenuDrawView 的成员函数。如果返回到类视图窗口，可以看到 OnEditUndo 确实已添加到类 CMenuDrawView 中。

在类视图中单击 OnEditUndo 成员函数将返回到“编辑”窗口，您可以在其中查看向导提供的函数简单模板，并准备插入您的代码。如表 6.1 所示，仅向 OnEditUndo 添加了三行。第 05 行获取当前文档指针。第 06 行递减 NumLines 变量（从而删除绘图中的最后一行）。第 07 行调用 UpdateAllViews，以便在不包含最后一行的情况下重绘图像。请注意，反复使用命令 编辑 > 删除行 将一次删除绘图中的一行，并且第 06 行中的 if 语句可防止 NumLines 低于零。

表 6.1 MenuDrawView.cpp (Ver. 1.0) 中的 OnEditUndo 清单

```
01 /* This is the listing of OnEditUndo */
02 void CMenuDrawView::OnEditUndo()
03 {
04     // TODO: Add your command handler code here
05     CMenuDrawDoc* pDoc = GetDocument();
06     if (pDoc->NumLines!=0) { pDoc->NumLines--; }
07     pDoc->UpdateAllViews(NULL);
08 }
```

### 6.1.5 包含加速键

您可以构建并执行 MenuDraw 程序，包括上文第 6.1.4 节中的修订和表 6.1 的代码。执行程序时，您会发现它允许您使用鼠标左键和右键绘制线条，并且当您想要删除最近的一条线时，单击 **编辑 > 删除行** 将删除它。如果使用快捷键 Alt+E+D，您也可以在不单击鼠标的情况下删除一行。但是，下拉菜单项“删除行”中宣传的 Ctrl+R 命令尚未生效，因为我们仍需插入它。

要插入此加速键，请返回到资源视图窗口。单击加速器“+”号以展开它，然后双击 IDR_MAINFRAME 以查看加速键的显示。如图 6.13 所示，各种命令的对象 ID 将出现在“编辑”窗口中，以及默认提供的加速键。请注意，熟悉的用于剪切的 Ctrl+X 和用于粘贴的 Ctrl+V 都在其中。还请注意，ID_EDIT_UNDO 以 Ctrl+Z 作为默认加速键出现。您可以单击此行将其高亮显示，并双击“Z”条目以弹出一个小编辑框（如图 6.13 所示），在其中可以将 Z 更改为 R。这里有几个选项，例如，使用 Alt 键而不是 Ctrl 键。但是，只需将 Z 更改为 R 即可提供我们所需的加速键 Ctrl+R（“R”表示“Remove”）。

![](img/38091df2d0fa8b61e4b8117934be7c84_226_0.png)

图 6.13 的“编辑”窗口中的加速键表还包括另一个 ID_EDIT_UNDO 条目，显示未宣传的加速键 Alt+Backspace。可以通过单击各个行和条目并对“修饰键”或“键”进行所需更改，轻松编辑任何加速键行。为了说明这一点并提供另一个方便的“删除行”加速键，我们将编辑 ID_EDIT_UNDO 的第二个条目。单击加速器表行 ID_EDIT_UNDO（指示 Alt+Backspace）。在该行上，单击 Alt，并在出现的框中，通过单击空行将 Alt 替换掉。现在单击 VK_Back，在其框中向下滚动到 VK_Left 并单击它。此第二个 ID_EDIT_UNDO 行现在应显示“none”和“VK_Left”（这是左箭头键）作为条目。

此时，构建并执行 MenuDraw 应该生成一个带有整齐菜单栏和工具栏的完整程序。操作程序时，您应该能够像以前一样使用鼠标右键和左键绘制线条。您还应该能够通过单击 编辑 > 删除行、使用快捷键 Alt+E+D、使用菜单中指示的加速键 Ctrl+R，或使用未宣传的左箭头键（也充当加速键）来删除线条。文件夹 Chap6\MenuDraw 中的 MenuDraw Version 1.0 项目包含我们在第 6.1 节中所做的所有更改。请注意，实际 C++ 编程中的唯一更改是将表 6.1 的 OnEditUndo 函数添加到视图类并仅提供三行额外代码。资源编辑过程非常强大。它在使用 Visual C++ 编程以及实现 Windows 程序的外观和感觉方面起着重要作用。

表 6.2 MenuDrawView.cpp (Ver. 2.0) 中的 CMenuDrawView 清单

```
01 /* This is the listing of CMenuDrawView */
02 CMenuDrawView::CMenuDrawView()
03 //: m_LineStyle(T(""))
04 {
05 // TODO: add construction code here
06 m_LineStyle = "Solid";
07 m_SolidPen.CreatePen (PS_SOLID, 2, RGB(0,0,255));
08 m_DashedPen.CreatePen (PS_DASH, 1, RGB(0,0,255));
09 }
```

MenuDraw Version 2.0 项目包含此更改，您可以在文件夹 Chap6\2_MenuDraw 中找到它。您可以构建并执行它以熟悉 Version 2。绘制几条线，然后单击“线条样式”查看其效果。在本节的其余部分，我们将从之前的程序 MenuDraw Version 1.0 开始，并将其修订为 MenuDraw 2.0。

修订版本 1 的第一步是在视图类中提供虚线笔和实线笔。为此，我们将 CPen 对象 m_DashedPen 和 m_SolidPen 创建为 CMenuDrawView 的成员变量。我们通过在类视图窗口中右键单击 CMenuDrawView 并选择“添加 > 添加变量”来完成此操作。在两种情况下，类名 CPen 都用作变量类型。由于我们不再需要 m_BluePen，因此可以将其删除。为此，请在工作区窗口中双击 m_BluePen。这将带您进入类 CMenuDrawView 的声明中 m_BluePen 声明为成员变量的行。您可以简单地删除此行，或使用 "/*" 将其注释掉。完成后，请注意 m_BluePen 不再作为成员变量出现在视图类中。您还需要从构造函数 CMenuDrawView 中删除初始化 m_BluePen 的语句。除了添加新的笔对象外，我们还需要向视图类添加一个更多的成员变量。这将定义我们处于虚线模式还是实线模式。让我们将新变量命名为 m_LineStyle，并将其声明为 CString 变量类型。

我们在视图类构造函数 CMenuDrawView 中初始化 m_LineStyle、m_SolidPen 和 m_DashedPen，如表 6.2 所示。在这里，您可以看到在第 03 行我们已注释掉 m_LineStyle 的默认初始化，而第 06 行将初始线条样式定义为“Solid”。第 07 行创建一个宽度为两像素的实线蓝色笔，第 08 行创建一个用于虚线的蓝色笔。顺便说一句，虚线笔样式只允许宽度为一个像素。

表 6.3 MenuDrawView.cpp (Ver. 2.0) 中的 OnDraw 清单

```
/* This is the listing of OnDraw */
void CMenuDrawView::OnDraw(CDC* pDC)
{
    CMenuDrawDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc); if (!pDoc) return;
    // TODO: add draw code for native data here
    if (m_LineStyle == "Solid") pDC->SelectObject(&m_SolidPen);
    if (m_LineStyle == "Dashed") pDC->SelectObject(&m_DashedPen);
    for (int i=0; i < pDoc->NumLines; i++) {
        pDC->MoveTo(pDoc->PPoint[i][0]);
        pDC->LineTo(pDoc->PPoint[i][1]);
    }
}
```

在定义实线笔和虚线笔后，我们需要根据 m_LineStyle 的状态为绘图操作选择正确的笔。表 6.3 显示了修订后的 OnDraw 函数清单，其中第 07 行和第 08 行根据 m_LineStyle 选择 m_SolidPen 或 m_DashedPen 进行绘制。然后，第 09–12 行的 for 循环以正常方式绘制存储的线条图。同样，绘图也发生在鼠标绘图函数 OnLButtonDown 中，并且必须在那里根据 m_LineStyle 选择实线笔或虚线笔。两行与 OnDraw（表 6.3）的第 07 行和第 08 行等效的行已插入 OnLButtonDown 以执行选择。这些可以在表 6.4 的 OnLButtonDown 中看到，同样在第 07 行和第 08 行。

如果您一直在跟随本修订过程来创建 MenuDraw Version 2.0，那么您现在有一个可以构建和执行的程序。但是，它只会绘制实线，因为我们尚未通过更改 m_LineStyle 的值来更改线条样式的机制。我们现在引入一个用于切换 m_LineStyle 的函数，该函数由菜单栏项“线条样式”激活。首先，我们通过
