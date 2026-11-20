
(std::min)(first.y, second.y),
(std::max)(first.x, second.x),
(std::max)(first.y, second.y));
int width {penWidth == 0 ? 1 : penWidth}; // Inflate rect by at least 1
m_EnclosingRect.InflateRect(width, width);
}

AddSegment() 成员函数的实现应更改为：

```
void CCurve::AddSegment(const CPoint& point)
{
    m_Points.push_back(point); // Add the point to the end

    // Modify the enclosing rectangle for the new point
    int width {m_PenWidth == 0 ? 1 : m_PenWidth}; // Deflate rect by at least 1

    m_EnclosingRect = CRect(std::min(point.x, m_EnclosingRect.left),
                            (std::min)(point.y, m_EnclosingRect.top),
                            (std::max)(point.x, m_EnclosingRect.right),
                            (std::max)(point.y, m_EnclosingRect.bottom));
    m_EnclosingRect.InflateRect(width, width);
}
```

这样就涵盖了元素类。现在你必须修改 Sketcher 的其余部分，以使用新的元素构造函数。

## 在视图中创建元素

你需要做的最后一项更改是 CSketcherView 的 CreateElement() 成员函数。由于你已将笔宽作为参数添加到每个形状的构造函数中，因此必须更新对构造函数的调用以反映此更改。请将 CSketcherView::CreateElement() 的定义更改为以下内容：

```
std::shared_ptr<CElement> CSketcherView::CreateElement() const
{
    // Get a pointer to the document for this view
    CSketcherDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc); // Verify the pointer is good

    // Get the current element color
    COLORREF color {static_cast<COLORREF>(pDoc->GetElementColor())};

    int penWidth{pDoc->GetPenWidth()}; // Get current pen width

    // Now select the element using the type stored in the document
    switch(pDoc->GetElementType())
    {
    case ElementType::RECTANGLE:
        return std::make_shared<CRectangle>(m_FirstPoint, m_SecondPoint,
                                            color, penWidth);
    case ElementType::CIRCLE:
        return std::make_shared<CCircle>(m_FirstPoint, m_SecondPoint,
                                         color, penWidth);
    case ElementType::CURVE:
        return std::make_shared<CCurve>(m_FirstPoint, m_SecondPoint,
                                         color, penWidth);
    case ElementType::LINE:
        return std::make_shared<CLine>(m_FirstPoint, m_SecondPoint,
                                        color, penWidth);
    default:
        // Something's gone wrong
        AfxMessageBox(_T("Bad Element code"), MB_OK);
        AfxAbort();
        return nullptr;
    }
}
```

每个构造函数调用现在都将笔宽作为参数传递。这通过你添加到文档类中的 GetPenWidth() 函数从文档中检索。

## 试用对话框

现在你可以构建并运行最新版本的 Sketcher，以查看笔对话框的工作情况。选择“笔 + 宽度”菜单选项或关联的工具栏按钮将显示该对话框，以便你可以选择笔宽。图 16-6 显示的屏幕是运行 Sketcher 程序时可能看到的典型画面。

![](img/a15a882028969bf2beb78a417e3d0eec_801_0.png)

图 16-6

请注意，该对话框是一个完全独立的窗口。你可以拖动它以将其定位到想要的位置。你甚至可以将其拖到 Sketcher 应用程序窗口之外。

## 使用旋转按钮控件

现在你可以了解旋转按钮在 Sketcher 中如何提供帮助。当你希望将输入限制在给定的整数范围内时，旋转按钮特别有用。它通常与另一个控件（称为伙伴控件）关联使用，该伙伴控件显示旋转按钮修改的值。关联的控件通常是编辑控件，但不一定非得是。

在 Sketcher 中能够以不同的查看比例进行绘图将非常好。如果你有方法更改比例，则可以在想要填充杰作的精细细节时放大，并在处理整个景象时再次缩小。你可以将旋转控件应用于文档视图中的缩放管理。绘图比例将是视图特定的属性，你希望元素绘图函数考虑视图的当前比例。修改现有代码以处理视图缩放所需的工作比设置控件要多得多，因此首先了解如何创建旋转按钮并使其工作。

## 添加比例菜单项和工具栏按钮

第一步是提供显示比例对话框的方法。转到资源视图并打开 IDR_SKETCHTYPE 菜单。你将在“视图”菜单的末尾添加一个“比例”菜单项。将“视图”菜单中未使用菜单项的标题输入为 Scale.... 此项将打开比例对话框，因此你在标题末尾加上省略号以指示这一点。默认 ID 为 ID_VIEW_SCALE。你可以通过右键单击新菜单项并选择“插入分隔符”在其前面添加一个分隔符。菜单现在应如图 16-7 所示。为菜单项添加合适的 Prompt 属性值。

![](img/a15a882028969bf2beb78a417e3d0eec_802_0.png)

图 16-7

你也可以为此菜单项添加一个带有位图图像的工具栏按钮来表示缩放。请确保按钮的 ID 也设置为 ID_VIEW_SCALE。

## 创建旋转按钮

你已有菜单项；现在需要一个配套的对话框。在资源视图中，通过右键单击“对话框”文件夹并选择“插入对话框”来添加新对话框。将资源的 ID 更改为 IDC_SCALE_DLG，并将对话框的 Caption 属性更改为“设置绘图比例”。

单击工具箱中的旋转控件，然后单击对话框中要放置它的位置。接下来，右键单击旋转控件以显示其属性。将其 ID 更改为比默认值更有意义的名称，例如 IDC_SPIN_SCALE。现在查看旋转按钮的属性，如图 16-8 所示。

Arrow Keys 属性已设置为 True，这使你可以使用键盘上的箭头键操作旋转按钮。你还应将 Set Buddy Integer 属性（指定伙伴控件值为整数）和 Auto Buddy（提供自动选择伙伴控件）都设置为 True。后者的效果是，选定为伙伴的控件会自动成为对话框中先前定义的控件。目前这是“取消”按钮，这并不理想，但你稍后将看到如何更改此设置。Alignment 属性决定旋转按钮相对于其伙伴的显示方式。你应将其设置为“右对齐”，以便旋转按钮附加到其伙伴控件的右边缘。

接下来，从工具箱窗格中选择编辑控件并单击对话框中要放置它的位置，在旋转按钮的左侧添加一个编辑控件。将编辑控件的 ID 更改为 IDC_SCALE。你可以将其 Align Text 属性值更改为 Center。

为了使编辑控件的内容非常清晰，你可以在对话框中编辑控件的左侧添加一个静态控件，并将其标题输入为“视图比例：”。你可以按住 Shift 键的同时单击这三个控件来全选它们。按 F9 功能键可以整齐地对齐控件，或者你可以使用“格式”菜单。

![](img/a15a882028969bf2beb78a417e3d0eec_803_0.png)

图 16-8

## 控件的制表符序列

对话框中的控件有所谓的制表符序列。这是按 Tab 键时焦点从一个控件转移到下一个控件的顺序，最初由你向对话框添加控件的顺序决定。你可以通过从主菜单中选择“格式”>“制表符顺序”或按 Ctrl+D 来查看当前对话框的制表符序列。图 16-9 显示了旋转控件与其伙伴控件协同工作所需的制表顺序。

![](img/a15a882028969bf2beb78a417e3d0eec_803_1.png)

图 16-9
