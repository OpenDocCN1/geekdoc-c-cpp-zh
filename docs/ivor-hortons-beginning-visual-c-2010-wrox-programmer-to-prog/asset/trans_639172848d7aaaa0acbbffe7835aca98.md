

以这种方式更改映射模式可能看起来很奇怪，但请记住，映射模式只不过是定义如何将逻辑坐标转换为设备坐标。无论您设置什么模式（因此也决定了坐标转换算法），它都适用于所有后续的设备上下文函数，直到您更改它为止，并且您可以随时更改它。当您设置新模式时，后续的设备上下文函数调用只需使用新模式定义的转换算法。您使用 MM_ANISOTROPIC 来计算文档的像素大小，因为这是将缩放纳入过程的唯一方法；然后您切换到 MM_TEXT 来设置滚动条，因为您需要以像素为单位才能使其正常工作。真的很简单，一旦您知道如何操作。

## 设置滚动条

您必须在 CSketcherView 的 OnInitialUpdate() 成员中最初为视图设置滚动条。将该函数的先前实现更改为以下内容：

```
void CSketcherView::OnInitialUpdate()
{
   ResetScrollSizes();
   CScrollView::OnInitialUpdate();   // Set up the scrollbars
}
```

您所要做的就是调用刚刚添加到视图中的 ResetScrollSizes() 函数。这会处理所有事情——好吧，几乎所有事情。CScrollView 对象需要设置一个初始范围，以便 OnPrepareDC() 能够正常工作，因此您需要向 CSketcherView 构造函数添加一条语句：

```
CSketcherView::CSketcherView()
   : m_FirstPoint(CPoint(0,0))        // Set 1st recorded point to 0,0
   , m_SecondPoint(CPoint(0,0))       // Set 2nd recorded point to 0,0
   , m_pTempElement (NULL)            // Set temporary element pointer to 0
   , m_pSelected (NULL)               // No element selected initially
   , m_MoveMode(FALSE)                // Set move mode off
   , m_pTempNode (CPoint(0,0))        // Set origin node to zero
   , m_FirstNode(CPoint(0,0))         // Initialize to zero
   , m_Scale(1)                       // Set scale to 1:1
{
   SetScrollSizes(MM_TEXT, CSize(0,0)); // Set arbitrary scrollbars
}
```

这条额外的语句只是用任意范围调用 SetScrollSizes()，以便在绘制视图之前初始化滚动条。当视图第一次绘制时，OnInitialUpdate() 中的 ResetScrollSizes() 函数调用会正确设置滚动条。

当然，每次视图比例发生变化时，您都需要在重绘视图之前更新滚动条。您可以在 CSketcherView 类的 OnViewScale() 处理程序中处理此问题：

```
void CSketcherView::OnViewScale()
{
   CScaleDialog  dlg;                 // Create a dialog object
   dlg.m_Scale = m_Scale;             // Pass the view scale to the dialog
   if(dlg.DoModal() == IDOK)
   {
       m_Scale = dlg.m_Scale;        // Get the new scale
       ResetScrollSizes();            // Adjust scrolling to the new scale
       InvalidateRect(0);             // Invalidate the whole window
   }
}
```

有了 ResetScrollSizes() 函数，处理滚动条并不复杂。那一行额外的代码就涵盖了所有内容。

现在您可以生成项目并运行应用程序。您会看到滚动条按预期工作。请注意，每个视图都维护自己的比例因子，与其他视图独立。

## 使用 CTaskDialog 类

CTaskDialog 类是 Visual C++ 2010 的一项新功能，可让您以编程方式创建和显示各种消息框和输入对话框。虽然 CTaskDialog 易于使用，但它有一些限制。首先，它仅在您的应用程序运行在 Windows Vista 或更高版本下时才有效。如果您想使用它，同时还要支持早期版本的 Windows，则必须以旧式方式作为替代方案进行编程，因此它并不能为您节省任何精力。其次，如果您以所见方式为输入对话框创建对话框资源，那么在对话框的外观和工作方式方面将拥有更大的灵活性。由于这些限制，我将简要讨论该类，并且不会将其集成到 Sketcher 中。

要在源文件中使用 CTaskDialog 类，需要为 afxTaskDialog.h 添加 #include 指令。您可以编程使用此类，但仅在受支持时才使用，如下所示：

```
if(CTaskDialog::IsSupported())
{
    // Use CTaskDialog
}
else
{
    // Use a dialog derived from CDialog or use AfxMessageBox()
}
```

CTaskDialog 中的静态 IsSupported() 函数在应用程序运行的操作系统环境支持它时返回 TRUE。

## 显示任务对话框

创建 CTaskDialog 对话框并显示它的最简单方法是调用该类的静态 ShowDialog() 成员。由于您没有显式的 CTaskDialog 对象，因此无法超出 ShowDialog() 函数提供的基本选项进行任何操作，因此这主要是调用 AfxMessageBox() 的一种更复杂的替代方案。ShowDialog() 函数的原型如下：

```
static INT_PTR ShowDialog(
    const CString& content,
    // Content of the dialog
    const CString& mainInstr,
    const CString& title,
    int nIDCommandFirst,
    int nIDCommandLast,
    int buttons = TDCBF_YES_BUTTON | TDCBF_NO_BUTTON,
    int nOptions = TDF_ENABLE_HYPERLINKS | TDF_USE_COMMAND_LINKS,
    const CString& footer = _T(""));
```

nIDCommandFirst 和 nIDCommandLast 参数指定一组 ID，这些 ID 应标识应用程序字符串表资源中的条目。对于每个有效 ID，都会创建一个命令按钮，表中的字符串将显示为命令按钮的标题。您需要确保 nIDCommandFirst 参数的值大于您可能使用的任何其他按钮的 ID，例如 IDOK 和 IDCANCEL。如果您通过字符串表的资源编辑器创建 ID，这不应该是个问题。

buttons 参数指定用户可以单击以关闭对话框的常用按钮。除了默认值外，您还可以使用 TDCBF_OK_BUTTON、TDCBF_CANCEL_BUTTON、TDCBF_RETRY_BUTTON 和 TDCBF_CLOSE_BUTTON。这些是标识按钮的单比特掩码。当您希望在对话框中显示两个或更多按钮时，请将它们按位 OR 组合在一起。

除了所示的默认值外，您还可以通过 nOptions 参数指定许多标准选项。您可以在对话框类的 SetOptions() 函数文档中找到这些选项。

返回的整数值反映了用户关闭对话框所做的选择。这将是用于关闭对话框的被单击控件的 ID。如果单击的是命令按钮，则 ID 将是标识字符串表中条目的 ID。如果单击常用按钮以关闭对话框，则返回的值将是 IDYES、IDNO、IDOK、IDCANCEL、IDRETRY 或 IDCLOSE 之一。

以下是一段代码片段，展示了您可能如何使用 ShowDialog() 函数：

```
CString content(_T("Modal Line Type Options"));
CString mainInst(_T("Choose the line type you want to use or click Cancel to exit:"));
CString title(_T("Line Type Chooser"));
int result = CTaskDialog::ShowDialog(
    content,
    mainInst,
    title,
    IDS_SOLID_LINE,
    IDS_DASHED_LINE,
    TDCBF_CANCEL_BUTTON
);
```

要使此片段成功编译和执行，您需要定义 IDS_SOLID_LINE、IDS_DOTTED_LINE、IDS_DOTDASH_LINE 和 IDS_DASHED_LINE 符号，并赋予连续值。您可以通过单击“资源”窗格中的字符串表资源并按 Insert 键添加新字符串来创建新符号。然后您将能够编辑新条目的 Caption、ID 和 Value 属性。

显示的对话框如图 18-11 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1127_0.png)

图 18-11

要在对话框关闭时获取其中的数据，可以使用以下代码：

```
switch(result)
{
case IDS_SOLID_LINE:
    m_LineType = SOLID;
    break;
case IDS_DOTTED_LINE:
    m_LineType = DOTTED;
    break;
case IDS_DOTDASH_LINE:
    m_LineType = DOTDASH;
    break;
case IDS_DASHED_LINE:
    m_LineType = DASHED;
    break;
case IDCANCEL:
    break;
default:
    CTaskDialog::ShowDialog(
        _T("Error Choosing Line Type"),
        _T("Invalid return from dialog!"),
        _T("Error"),
        0,
        0,
        TDCBF_OK_BUTTON
    );
    break;
}
```

此片段根据 ShowDialog() 函数返回的值设置成员变量 m_lineType 的值。该函数返回与用于终止对话框的单击命令按钮或常用按钮相对应的符号值。default 情况中有一种机制，可使用 ShowDialog() 函数显示错误对话框。这将字符串参数作为文本提供，而不是创建 CString 对象。

## 创建 CTaskDialog 对象

使用类构造函数创建 CTaskDialog 对象时，您在对话框上能做的事情更加灵活，因为有可用的函数可让您自定义对话框对象。有两个构造函数，其参数与 ShowDialog() 函数的参数相似。一个具有用于指定命令控件 ID 范围的参数，另一个则没有。不带命令控件参数的构造函数原型如下：

