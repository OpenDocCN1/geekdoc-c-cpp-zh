
![](img/38091df2d0fa8b61e4b8117934be7c84_287_0.png)

### 图 7.15 已完成的单选按钮对话框

单击每个新的单选按钮，打开其属性窗口以更改标题和 ID。顶部按钮的标题应为“黑色像素网格”，ID 为 IDC_BPGrid。第二个应标记为“灰色像素网格”，ID 为 IDC_GPGrid，第三个应为“网格关闭”，ID 为 IDC_GridOff。按喜好定位、排列按钮和组。最终布局如图 7.15 所示。

排列好所有内容后，右键单击整个“设置捕捉和网格”对话框，从选项窗口中选择“添加类”。您应该会看到类向导窗口，准备为您的对话框资源创建新类。我们在类名框中输入了 CSnapGridDialog，并在基类框中选择了 CDialog。请注意该类的默认对话框 ID 和文件名 SnapGridDialog.h 及 SnapGridDialog.cpp。单击“完成”按钮创建类。检查类视图窗口应可确认其存在。此时，必须为每个单选按钮添加一个函数。将“设置捕捉和网格”对话框窗口带回编辑窗口。右键单击第一个单选按钮（Snap On），从其属性窗口中选择“添加事件处理程序”。在事件处理程序向导中，在消息类型框中选择 BN_CLICKED，并接受默认函数名 OnBnClickedSnapOn，确保在类列表中选择了 CSnapGridDialog。单击“添加并编辑”按钮创建函数。继续为 IDC_SnapOff、IDC_BPGrid、IDC_GPGrid 和 IDC_GridOff 添加函数的过程。Grid Off 的事件处理程序窗口如图 7.16 所示作为示例。

![](img/38091df2d0fa8b61e4b8117934be7c84_288_0.png)

### 图 7.16 为 Grid Off 按钮添加处理函数

我们还需要一个函数来初始化“设置捕捉和网格”对话框中的单选按钮。可以通过在类视图窗口中右键单击类 CSnapGridDialog 并选择“属性”来实现。在属性窗口中，单击工具栏上的“重写”按钮（位于右侧），然后向下滚动到 OnInitDialog。在 OnInitDialog 的右侧，单击并选择“添加”以创建一个 OnInitDialog 函数，该函数将在每次显示“设置捕捉和网格”对话框时执行。此函数将在显示对话框时用于适当地初始化单选按钮。此时，使用类视图检查 CSnapGridDialog 类。您应该能看到五个按钮的“BnClicked”成员函数和成员函数 OnInitDialog。我们还需要两个成员变量用于对话框操作。可以通过右键单击 CSnapGridDialog 并从选项窗口中选择“添加 > 添加变量”来添加它们。应添加整型变量 m_DialogPixGrid 和 m_DialogSnap，以作为视图类变量 m_PixGrid 和 m_SnapGrid 的对应项。

## 7.4.3 为对话框准备代码

所有函数和变量均已就绪，我们可以开始添加程序代码。首先考虑函数 OnSnapandgrid，它将创建对话框对象、显示它，然后实现对话框的结果。表 7.5 显示了函数清单。第 05 行声明了类 CSnapGridDialog 的对象 DialogWindow。第 06 行和第 07 行随后初始化 m_DialogSnap 和 m_DialogPixGrid，以用于显示单选按钮。第 08 行调用 DoModal 函数，显示“设置捕捉和网格”的对话框窗口。单击“确定”按钮关闭对话框后，第 10 行和第 11 行设置 m_SnapGrid 和 m_PixGrid 的结束值。第 13 行和第 14 行随后更新文档窗口。

当在表 7.5 的第 08 行中调用 DoModal 函数时，类 CSnapGridDialog 的 OnInitDialog 函数会自动执行以初始化对话框窗口。我们用于 OnInitDialog 的函数如表 7.6 所示，其中添加的代码由第 06–10 行的五个 if 语句组成。在这里，您可以看到变量 m_DialogSnap 和 m_DialogPixGrid 正在用于设置单选按钮。在每种情况下，函数 CheckDlgButton

| 行号 | 代码 |
|---|---|
| 01 | /* This is the Listing of OnSnapandgrid */ |
| 02 | void CSnapDrawView::OnSnapandgrid() |
| 03 | { |
| 04 | // TODO: Add your command handler code here |
| 05 | CSnapGridDialog DialogWindow; |
| 06 | DialogWindow.m_DialogSnap = m_SnapGrid; |
| 07 | DialogWindow.m_DialogPixGrid = m_PixGrid; |
| 08 | if (DialogWindow.DoModal() == IDOK) |
| 09 | { |
| 10 | m_SnapGrid = DialogWindow.m_DialogSnap; |
| 11 | m_PixGrid = DialogWindow.m_DialogPixGrid; |
| 12 | } |
| 13 | CSnapDrawDoc* pDoc = GetDocument(); |
| 14 | pDoc->UpdateAllViews(NULL); |
| 15 | } |

### 表 7.6 SnapGridDialog.cpp (Ver. 3.0) 中的 OnInitDialog 清单

```
01 /* This is the listing of OnInitDialog */
02 BOOL CSnapGridDialog::OnInitDialog()
03 {
04 CDialog::OnInitDialog();
05 // TODO: Add extra initialization here
06 if (m_DialogSnap == 1) {CheckDlgButton (IDC_SnapOn,1);}
07 if (m_DialogSnap == 0) {CheckDlgButton (IDC_SnapOff,1);}
08 if (m_DialogPixGrid == 2) {CheckDlgButton (IDC_BPGrid,1);}
09 if (m_DialogPixGrid == 1) {CheckDlgButton (IDC_BPGrid,1);}
10 if (m_DialogPixGrid == 0) {CheckDlgButton (IDC_GridOff,1);}
11 return TRUE; // return TRUE unless you set the focus to a control
12 // EXCEPTION: OCX Property Pages should return FALSE
13 }
```

当 if 语句满足时执行。按钮 ID 定义特定的按钮，参数“1”表示按钮应为“开”。请记住，我们已初始化 m_SnapGrid = 1 和 m_PixGrid = 2，因此第一次执行时，第 06 行和第 08 行将设置对话框中的相应单选按钮。第一次通过后，根据表 7.5 的第 06 行和第 07 行，上次使用该框的值将传回 OnInitDialog。然后对话框将使用重置的按钮重新激活。

编程过程的最后一步是定义单击每个单选控件按钮时发生的操作。这些是我们在 CSnapGridDialog 类中建立的 BN_CLICKED 消息函数。代码非常简单，每个函数将其中一个变量更改为与单击的按钮相适应的值。OnBnClickedSnapOff 函数如表 7.7 所示作为示例。此处添加的唯一代码行是第 05 行，显示 m_DialogSnap = 0。同样，OnBnClickedSnapOn 函数设置 m_DialogSnap = 1，而 OnBnClickedBPGrid 函数导致 m_DialogPixGrid = 2，等等。

编译前，请务必在 SnapDrawView.cpp 文件中插入针对文件 SnapGridDialog.h 的包含语句。这是使对话框类和函数对视图类可用所必需的。

### 表 7.7 SnapGridDialog.cpp (Ver. 3.0) 中的 OnBnClickedSnapOff 清单

```
/* This is the listing of OnBnClickedSnapOff */
void CSnapGridDialog::OnBnClickedSnapOff()
{
// TODO: Add your control notification handler code here
m_DialogSnap = 0;
}
```

图 7.17 显示了 SnapDraw 程序，其中四个打开的文档以平铺排列（通过选择“窗口 > 平铺”获得）。活动窗口 Drawing1 具有粗像素网格，并显示了一个关闭吸附到网格的简单图形。1Square.snp 文档的网格设置为黑色像素。文档 2Square.snp 显示灰色像素，而文档 3Square.snp 显示像素网格已关闭。

![](img/38091df2d0fa8b61e4b8117934be7c84_291_0.png)

### 图 7.17 具有各异捕捉和网格设置的平铺窗口

## 7.5 多文档滚动 (版本 4.0)

我们现在继续开发 SnapDraw 4.0 版本，该版本包括在程序窗口中滚动每个文档窗口的功能，以及以横向方向全尺寸打印标准页面的功能。新修订版位于文件夹 Chap74_SnapDraw 中。在生成和执行它时，请注意每个窗口中的滚动条，它们允许您滚动文档的像素网格。此外，当您选择横向方向并打印文档时，您将看到其适当大小。单击“文件 > 打印预览”，您将看到完整的横向页面。此版本的 SnapDraw 基于我们在第 5.7 节中讨论的程序 SimpleDrawPrint 之前引入的 MM_LOENGLISH 映射模式。

将 SnapDraw 3.0 修订为 SnapDraw 4.0 需要进行一些代码更改，以将 CSnapDrawView 的基类从原始默认的 CView 更改为滚动类 CScrollView。在第 5.7 节中，在设置 SimpleDrawPrint 程序时，我们在 MFC 应用程序项目的初始设置中更改了基类为 CScrollView。在那里，我们使用生成的类窗口选择 CScrollView 作为基类。此时，我们正在处理一个已建立的程序，希望在不重建整个项目的情况下更改基类。为了以最小的努力完成此操作，我们从头文件 SnapDrawView.h 顶部附近开始，该声明将类 CSnapDrawView 声明为从 CView 派生。声明的此初始语句应从：

```
class CSnapDrawView : public CView
```

更改为：

```
class CSnapDrawView : public CScrollView
```

此外，文件 SnapDrawView.cpp 顶部（“include”语句之后）的两行也需要更改以反映新的基类。这两行应编辑为：

```
IMPLEMENT_DYNCREATE(CSnapDrawView, CScrollView)
BEGIN_MESSAGE_MAP(CSnapDrawView, CScrollView)
```
