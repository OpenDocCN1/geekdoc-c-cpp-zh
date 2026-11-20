

```cpp
void CSketcherView::OnLButtonUp(UINT nFlags, CPoint point)
{
    if(this == GetCapture())
        ReleaseCapture();    // Stop capturing mouse messages

    // If there is an element, add it to the document
    if(m_pTempElement)
    {
        GetDocument()->AddElement(m_pTempElement);
        InvalidateRect(NULL);    // Redraw the current window
        m_pTempElement = NULL;   // Reset the element pointer
    }
}
```

当然，在将元素添加到文档之前，必须先检查是否确实存在一个元素。用户可能只是单击了左鼠标按钮而没有移动鼠标。将元素添加到文档列表中后，调用 InvalidateRect() 以重绘当前视图的客户区。参数 0 会使视图中的整个客户区失效。由于橡皮筋过程的工作方式，如果不这样做，某些元素可能无法正确显示。例如，如果你绘制一条水平线，然后用相同的颜色橡皮筋一个矩形，使其顶部或底部边缘与该线重叠，那么线的重叠部分就会消失。这是因为正在绘制的边与下方的线进行 XOR 运算，因此你会恢复背景颜色。你还会将指针 m_pTempElement 重置，以避免在创建另一个元素时产生混淆。请注意，删除 m_pTempElement 的语句已被移除。

## 使用文档

保存所有修改后的文件后，你可以生成 Sketcher 的最新版本并运行它。现在你将能够创作诸如“快乐的程序员”之类的作品，如图 17-1 所示。

![](img/285328c3dc38864544b261ce1963585c_1054_0.png)

图 17-1

程序现在运行得更加真实了。它在文档对象中存储每个元素的指针，因此它们会根据需要自动重绘。程序在删除文档时也会正确清理文档数据。

程序中仍然存在一些你可以解决的限制。例如：

- 你可以使用程序中的“窗口 > 新建窗口”菜单选项打开另一个视图窗口。此功能内置于 MDI 应用程序中，它为现有文档打开一个新视图，而不是新文档。但是，如果你在一个窗口中绘图，元素不会在另一个窗口中绘制。元素永远不会出现在绘制它们的窗口之外，除非它们占据的区域出于其他原因需要重绘。

- 你只能在可见的客户区中绘图。如果能够滚动视图并在更大的区域上绘图，那就太好了。

- 你无法删除元素，因此如果犯了错误，你要么接受它，要么使用新文档重新开始。

这些都是相当严重的缺陷，加在一起使得程序目前几乎无法使用。你将在本章结束前克服所有这些问题。

## 改进视图

你可以尝试修复的第一个问题是绘制元素时更新所有显示的文档窗口。问题出在只有绘制元素的视图知道新元素。每个视图都独立于其他视图运行，它们之间没有通信。你需要安排任何向文档添加元素的视图让所有其他视图知道此事，并且它们需要采取适当的操作。

### 更新多个视图

文档类方便地包含一个名为 UpdateAllViews() 的函数，用于帮助解决这个特定问题。该函数本质上为文档向其所有视图发送消息提供了一种方式。你只需要在 CSketcherView 类的 OnLButtonUp() 函数中调用它，每当你向文档添加了新元素时：

```cpp
void CSketcherView::OnLButtonUp(UINT nFlags, CPoint point)
{
    if(this == GetCapture())
        // Stop capturing mouse messages
        ReleaseCapture();

    // If there is an element, add it to the document
    if(m_pTempElement)
    {
        GetDocument()->AddElement(m_pTempElement);
        GetDocument()->UpdateAllViews(NULL, 0, m_pTempElement); // Tell the views
        m_pTempElement = NULL; // Reset the element pointer
    }
}
```

当 m_pTempElement 指针不为 nullptr 时，该函数的特定操作已扩展为调用文档类的 UpdateAllViews() 成员。该函数通过导致每个视图中的 OnUpdate() 成员函数被调用来与视图通信。UpdateAllViews() 的三个参数在图 17-2 中描述。

![](img/285328c3dc38864544b261ce1963585c_1056_0.png)

图 17-2

传递给 UpdateAllViews() 函数调用的第一个参数通常是当前视图的 this 指针。这会抑制对当前视图的 OnUpdate() 函数的调用。当当前视图已经是最新状态时，这是一个有用的功能。在 Sketcher 的情况下，因为你正在进行橡皮筋操作，你希望当前视图也被重绘，因此通过将第一个参数指定为 0，你可以为所有视图（包括当前视图）调用 OnUpdate() 函数。这消除了像以前那样调用 InvalidateRect() 的需要。

在这里，你不使用 UpdateAllViews() 的第二个参数，但你确实通过第三个参数传递新元素的指针。通过传递新元素的指针，你允许视图确定其客户区的哪部分需要重绘。

要捕获传递给 UpdateAllViews() 函数的信息，你必须为视图类添加 OnUpdate() 成员函数的重写。你可以通过 CSketcherView 的属性窗口在类视图中执行此操作。如你所记得，你可以通过右键单击类名并在弹出菜单中选择“属性”来显示类的属性。如果你在属性窗口中单击“重写”按钮，你将能够在可重写的函数列表中找到 OnUpdate。单击函数名，然后单击相邻列下拉列表中显示的 <Add> OnUpdate 选项。你将能够在编辑器窗格中编辑你添加的 OnUpdate() 重写的代码。你只需要将下面的高亮代码添加到函数定义中：

```cpp
void CSketcherView::OnUpdate(CView* pSender, LPARAM lHint, CObject* pHint)
{
   // Invalidate the area corresponding to the element pointed to
   // if there is one, otherwise invalidate the whole client area
   if(pHint)
   {
      InvalidateRect(static_cast<CElement*>(pHint)->GetBoundRect());
   }
   else
   InvalidateRect(nullptr);
}
```

请注意，你必须取消注释生成的函数版本中至少第三个参数的名称；否则，它将无法与这里的附加代码一起编译。传递给视图类中 OnUpdate() 函数的三个参数对应于你在 UpdateAllViews() 函数调用中传递的参数。因此，pHint 包含新元素的地址。但是，你不能假设这总是如此。当视图首次创建时，OnUpdate() 函数也会被调用，但第三个参数为空指针。因此，该函数检查 pHint 指针是否不是 nullptr，只有在那时才获取作为第三个参数传递的元素的边界矩形。它通过将矩形传递给 InvalidateRect() 函数来使视图客户区中的此区域失效。当下一个 WM_PAINT 消息发送到视图时，此区域将由该视图中的 OnDraw() 函数重绘。如果 pHint 指针是 nullptr，则整个客户区将失效。

你可能会想在 OnUpdate() 函数中考虑重绘新元素。这不是个好主意。你应该只在响应 Windows WM_PAINT 消息时进行永久绘制。这意味着视图中的 OnDraw() 函数应该是唯一为文档数据启动任何绘制操作的内容。这确保了每当 Windows 认为必要时，视图都能正确绘制。

如果你生成并执行包含新修改的 Sketcher，你会发现所有视图都已更新以反映文档的内容。

## 滚动视图

为视图添加滚动功能乍看起来非常容易；实际上，水比最初看起来的更深、更浑浊，但不管怎样都跳进去吧。第一步是将 CSketcherView 的基类从 CView 更改为 CScrollView。这个新基类内置了滚动功能，因此你可以将 CSketcherView 类的定义更改为：

```cpp
class CSketcherView: public CScrollView
{
   // Class definition as before...
};
```

