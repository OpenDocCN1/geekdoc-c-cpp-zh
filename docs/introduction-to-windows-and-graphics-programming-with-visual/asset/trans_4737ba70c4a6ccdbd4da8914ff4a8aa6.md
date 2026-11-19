

![](img/38091df2d0fa8b61e4b8117934be7c84_235_0.png)

图 6.16 添加线条颜色菜单项

这些项与下拉菜单项相关联。关闭此“属性”窗口，然后单击“Red”菜单项以显示其“属性”窗口。请注意，默认命令 ID 为 ID_LINECOLOR_RED，以反映两个菜单项条目。我们将保留此 ID，但确实希望输入一个提示（用于状态栏）以反映单击“Red”所对应的操作。我们已输入“Change line color to red”。

现在可以为其他颜色输入更多下拉菜单项。我们已使用 &Green、&Blue 和 Black。输入所有这些项后，返回每个项的“属性”窗口以确认命令 ID，并为“提示”提供合适的条目。完成下拉菜单项后，构建并执行程序即可看到下拉菜单列表实际上已就位（虽然呈灰色），并准备好附加函数和代码。

### 6.3.1 为菜单项提供功能连接

我们现在已完成向 MenuDraw 3.0 版本添加菜单栏项“Line Color”及其下拉菜单项的工作。但是，我们尚未在这些项与程序之间建立任何功能连接。下一步是为每个菜单项添加事件处理程序函数。对于 Line Color > Red 序列，可以通过右键单击“Red”以打开选项窗口并选择“添加事件处理程序”来提供事件处理程序。事件处理程序的窗口

![](img/38091df2d0fa8b61e4b8117934be7c84_236_0.png)

图 6.17 创建事件处理程序函数

向导随后将出现。它包含默认命令名称：ID_LINECOLOR_RED 和高亮显示的消息类型：Command，以及默认函数处理程序名称：OnLinecolorRed（可编辑）。由于我们希望此处理程序函数位于视图类中，因此应在类列表中高亮显示 CMenuDrawView 类。按这些设置，如图 6.17 所示，在向导窗口中单击“添加和编辑”按钮将在视图类中创建 OnLinecolorRed 函数。对绿色、蓝色和黑色菜单项重复此过程以创建各自的处理程序函数。完成后，浏览 CMenuDrawView 成员函数以确保所有事件处理程序均已就位。另外，在继续添加函数代码之前，应将“帮助”菜单项单击并拖动到菜单栏项的最右端，以便菜单栏以标准形式出现。

现在可以开始编辑颜色函数，从下拉菜单项“Red”开始。在工作区的“类视图”窗口中，在 CMenuDrawView 类下，单击新成员函数 OnLinecolorRed 将其打开到“编辑”窗口。这是每次在下拉菜单中单击“Red”时将执行的函数。每次发生这种情况时，我们需要重置 m_Color 并重新定义实线和虚线画笔。表 6.7 所示的代码将完成此操作。第 06 行将 m_Color 定义为对应所选颜色红色。第 07 行调用一个用于重置实线和虚线画笔颜色的函数，该函数将在下面立即说明。最后，第 08 行通过调用 UpdateAllViews 重绘窗口以反映线条颜色的变化。

表 6.7 MenuDrawView.cpp (Ver. 3.0) 中的 OnLinecolorRed 清单

```cpp
/* This is the listing of OnLineColorRed */
void CMenuDrawView::OnLinecolorRed()
{
    // TODO: Add your command handler code here
    CMenuDrawDoc* pDoc = GetDocument();
    m_Color = RGB(255,0,0);
    ResetPens();
    pDoc->UpdateAllViews(NULL);
}
```

ResetPens 函数如表 6.8 所示。它已作为 CMenuDrawView 的成员函数添加，并根据需要使用成员变量 m_Color 来重置画笔颜色。第 04 行删除当前实线画笔，第 05 行根据当前 m_Color 值重新创建画笔。第 06 行和第 07 行同样更新虚线画笔。现在可以按照表 6.7 的相同格式完成 OnLinecolorGreen、OnLinecolorBlue 和 OnLinecolorBlack 函数，但需针对

表 6.8 MenuDrawView.cpp (Ver. 3.0) 中的 ResetPens 清单

```cpp
/* This is the listing of ResetPens */
void CMenuDrawView::ResetPens(void)
{
    m_SolidPen.DeleteObject();
    m_SolidPen.CreatePen(PS_SOLID, 2, m_Color);
    m_DashedPen.DeleteObject();
    m_DashedPen.CreatePen(PS_DASH, 1, m_Color);
}
```

所选颜色适用的 RGB 函数参数（黑色当然对应 0,0,0）。ResetPens 函数也将用于各函数中的画笔更新。创建并编码这些函数后，可以进行初始构建，然后执行修订版以查看其工作方式。Version 3.0 程序中尚未包含的唯一内容是 Line Color 下拉菜单中的复选标记功能。

### 6.3.2 提供复选标记

在各种菜单项被选中或设置的下拉菜单中，会在当前处于活动状态的菜单项旁放置一个“复选标记”。放置复选标记是通过更新命令用户界面来执行的。使用形式为 UPDATE_COMMAND_UI 的消息，可使用事件处理程序向导为其生成相应的函数。对于下拉菜单，此类消息在菜单显示前进行处理，并可以在满足其复选标记条件的任何项旁设置复选标记。复选标记条件的测试（以颜色“Red”为例）在默认名为 OnUpdateLineColorRed 的函数中进行，方式与 Line Color > Red 菜单项的命令由默认名为 OnLineColorRed 的函数处理的方式大致相同。事件处理程序向导建立 OnUpdateLineColorRed 函数，并提供到相应资源的所有内部链接。在函数中添加少量代码即可使其工作。

让我们看看为 Line Color > Red 菜单项设置复选标记的过程。从“资源视图”窗口中，将菜单栏放置到“编辑”窗口。然后单击“Line Color”项以查看下拉菜单。右键单击“Red”以获取选项菜单，然后单击“添加事件处理程序”。事件处理程序向导窗口（如图 6.18 所示）将随即打开，显示命令名称：ID_LINECOLOR_RED。在类列表框中选择希望消息处理程序作为其成员函数的类——在我们的情况中，这是视图类 CMenuDrawView。然后，选择消息类型：

![](img/38091df2d0fa8b61e4b8117934be7c84_239_0.png)

图 6.18 为“Red”添加更新命令函数

UPDATE_COMMAND_UI 以指示我们现在想要创建的是更新函数（当然，我们已创建了命令函数）。还要注意，默认函数处理程序名称：OnUpdateLinecolorRed 完全可以接受。对设置满意后，单击“添加和编辑”按钮，将成员函数 OnUpdateLinecolorRed 添加到类 CMenuDrawView。此过程也应对 Green、Blue 和 Black 重复。

添加完所有更新函数后，使用工作区窗口中的“类视图”查看 CMenuDrawView 类的完整成员函数（和成员变量）列表。特别要检查，确保已拥有四个新的 OnUpdateLinecolor... 成员函数，以及已创建的四个 OnLinecolor... 成员函数。图 6.19 显示了 CMenuDrawView 的成员函数和变量列表。此时，我们将向函数 OnUpdateLinecolorRed 添加代码。在“类视图”中单击函数名以在“编辑”窗口中显示它。只需向 OnUpdateLinecolorRed 添加一行代码，即可调用

![](img/38091df2d0fa8b61e4b8117934be7c84_240_0.png)

图 6.19 类 CMenuDrawView 的新成员函数

表 6.9 MenuDrawView.cpp (Ver. 3.0) 中的 OnUpdateLinecolorRed 清单

```cpp
01 /* This is the listing of OnUpdateLinecolorRed */
02 void CMenuDrawView::OnUpdateLinecolorRed(CCmdUI* pCmdUI)
03 {
04     // TODO: Add your command update UI handler code here
05     pCmdUI->SetCheck(m_Color==RGB(255,0,0));
06 }
```

SetCheck 函数。表 6.9 显示了完成的函数。第 05 行使用作为 OnUpdateLinecolorRed 参数列表中传递并在第 02 行中指示的命令界面指针。此指针在第 05 行中引用“Red”菜单项，SetCheck 函数将放置

