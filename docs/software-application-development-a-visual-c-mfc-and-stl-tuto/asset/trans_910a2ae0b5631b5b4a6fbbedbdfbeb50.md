

### 表 22.1 输出信号对话框窗口控件

| 对象 | 属性 | 设置 |
| :--- | :--- | :--- |
| 静态文本 | ID | IDD_OUTPUT_SIG_DLG_TXT |
| 静态文本 | 标题 | 输入初始输出信号标量或向量 |
| 编辑框 | ID | ID_OUTPUT_SIG_DLG_VALUE |
| 编辑框 | 多行 | 已选中 |
| 编辑框 | 水平滚动 | 已选中 |
| 编辑框 | 垂直滚动 | 已选中 |
| 编辑框 | 要回车 | 已选中 |
| 按钮 | ID | ID_OUTPUT_SIG_DLG_BTN_OK |
| 按钮 | 标题 | &确定 |
| 按钮 | ID | IDCANCEL |
| 按钮 | 标题 | &取消 |

## 22.6.1.1 插入对话框窗口并添加控件

插入一个新的对话框资源：将对话框的 ID 设置为 IDD_OUTPUT_SIG_DLG，标题设置为 OutputSignalDialog。保留对话框上的确定和取消按钮。按表 22.1 所示添加控件，并按图 22.3 所示将它们放置在对话框窗口上。

## 22.6.1.2 将类附加到对话框窗口

在工作区窗格的 ResourceView 选项卡中选择 IDD_OUTPUT_SIG_DLG 资源，以在编辑器区域显示相应的对话框窗口。右键单击对话框以调用 ClassWizard。将显示“添加类”消息框：创建一个名为 COutputSignalDialog 的新类，基类为 CDialog。

## 22.6.1.3 将变量附加到对话框窗口控件

打开 ClassWizard 并选择“成员变量”选项卡。将类名选择为 COutputSignalDialog，因为要添加的变量与对话框窗口控件相关。选择要添加变量的控件的 ID，单击“添加变量”，并按表 22.2 所示指定详细信息。向 CSignal 类添加一个同名的私有 CString 成员变量“m_strOutputSignal”，因为该变量将与对话框类的值相互更新。

![](img/6111abe16905abce988c6281cdf49178_669_0.png)

### 图 22.3 输出信号对话框窗口，显示表 22.1 中指定的控件。

### 表 22.2 IDD_OUTPUT_SIG_DLG 对话框资源的对话框窗口控件、变量名、类别和类型

| 控件 | 变量名 | 类别 | 类型 |
|---|---|---|---|
| ID_OUTPUT_SIG_DLG_VALUE | m_strOutputSignal | 值 | CString |

### 表 22.3 COutputSignalDialog 类的对象、ID、类和事件处理函数

| 对象 | ID | 类 | COMMAND 事件处理函数 |
|---|---|---|---|
| 确定按钮 | ID_OUTPUT_SIG_DLG_BTN_OK | COutputSignalDialog | OnOutputSignalDlgBtnOk() |
| 取消按钮 | IDCANCEL (默认) | COutputSignalDialog | OnCancel() |

## 22.6.1.4 为对话框窗口按钮添加功能

IDD_OUTPUT_SIG_DLG 对话框窗口的两个按钮为确定和取消。按表 22.3 为确定按钮添加事件处理函数。保留取消按钮的当前事件处理函数为 OnCancel()，因为它已调用 CDialog::OnCancel() 函数，因此不需要新代码。按如下所示编辑 COutputSignalDlgBtnOk() 函数。

```cpp
void COutputSignalDialog::OnOutputSignalDlgBtnOk()
{
    // TODO: Add your control notification handler code here
    // Diagram Eng (start)
    //AfxMessageBox("\n COutputSignalDialog::OnOutputSignalDlgBtnOk() \n", MB_OK, 0);
    // Update variable values with the Dlg Wnd control values
    UpdateData(TRUE);
    // Close the dialog wnd with OnOK()
    OnOK();
    // Diagram Eng (end)
}
```

## 22.6.1.5 为初始化变量添加功能

变量“m_strOutputSignal”是一个 CString 变量，它包含用户通过 COutputSignalDialog 对话框对象输入的字符串，并反映与块的输出连接对象相对应的相关 CSignal 类的输出信号的当前状态。

- 1. 按如下所示以粗体显示的方式，在 `CSignal` 类的构造函数中将此变量初始化为空，因为初始信号无效。
- 2. 不应调用 `ConvertStringToDouble()` 函数将 CString 值转换为双精度矩阵，因为初始信号无效且大小为零，这由信号数据矩阵的行数和列数“m_iNRows”和“m_iNCols”分别指示。

```cpp
CSignal::CSignal(void)
{
 // Init.
 m_iNrows = 0; // no initial output signal data, hence zero rows
 m_iNcols = 0; // no initial output signal data, hence zero cols
 m_iValidity = 0; // initial invalid signal
 m_strSignalName = "signal_name"; // default place-holder name
 m_strOutputSignal = ""; // no initial output signal data, hence empty string
 m_dSignalMatrix = NULL; // no initial output signal data, hence NULL matrix
}
```

- 3. 最后，应通过添加粗体所示的行来扩展 CSignal::ResetSignalData() 函数，将“m_strOutputSignal”变量设置为空字符串，与其他变量的值保持一致。

```cpp
void CSignal::ResetSignalData()
{
 int i;
 // MEMORY DELETE
 // Delete the arrays held at each of the entries of the column vector
 if (m_dSignalMatrix != NULL)
 {
 for (i = 0; i < m_iNrows; i++)
 {
 delete[] m_dSignalMatrix[i];
 }
 delete[] m_dSignalMatrix;
 }
 // -- RESET VARS
 m_iNrows = 0;
 m_iNcols = 0;
 m_iValidity = 0;
 m_strOutputSignal = ""; // required as a result of introducing a COutputSignalDialog object into the project.
 m_dSignalMatrix = NULL;
 return;
}
```

## 22.6.2 添加上下文菜单并更新用户输入

现在已构建了 COutputSignalDialog 对话框窗口，以允许用户直接为块的输出连接对象输入信号值，需要一个上下文菜单项来调用该对话框窗口，并应建立相关的底层机制，以将用户指定的信号数据更新到正确的基于连接的 CSignal 对象。实现此功能的一般步骤如下列出，具体详情将在后续部分中提供。

- 1. 添加一个上下文菜单项以设置初始输出信号。
- 2. 添加名为 OnSetOutputSignal() 的事件处理函数。
- 3. 添加 AssignOutputSignal() 函数以设置信号值。

### 表 22.4 上下文菜单设置：带有新 IDM_SET_OUTPUT_SIGNAL 条目的 ID、标题和提示

| ID | 标题 | 提示：状态栏和工具提示 |
|---|---|---|
| IDM_DELETE_ITEM | &删除项目 | 删除选定的项目\n删除选定的项目 |
| ID_EDIT_DELETE_GROUPED_ITEMS | &删除 &分组项目 | 删除矩形框内的项目\n删除分组项目 |
| IDM_FINE_MOVE_ITEM | &精细移动项目 | 项目的精细移动\n项目的精细移动 |
| IDM_INSERT_BEND_POINT | &插入折点 | 插入折点\n插入折点 |
| IDM_REVERSE_BLOCK_DIREC | &反转块 | 反转块方向\n反转块方向 |
| IDM_SET_OUTPUT_SIGNAL | 设置 &输出信号 | 设置基于块输出连接的信号\n设置输出信号 |
| IDM_SET_ITEM_PROPERTIES | &设置属性 | 设置项目属性\n设置项目属性 |

## 22.6.2.1 添加上下文菜单项以设置初始输出信号

表 22.4 显示了当前的上下文菜单设置：要添加的新菜单项“设置输出信号”以粗体显示。导航到菜单设计器并选择 ID 为 IDR_CONTEXT_MENU 的菜单。拖动上下文菜单列表底部的空白条目，即“设置属性”下方的条目，并将其放置在“反转块”和“设置属性”之间（按字母顺序）。按表 22.4 中以粗体列出的菜单项添加 ID、标题和提示。

## 22.6.2.2 添加名为 OnSetOutputSignal() 的事件处理函数

为新条目的事件消息附加功能：调用 ClassWizard（忽略“添加类”对话框窗口并按取消），将类名选择为 CDiagramEngDoc，并将对象 ID 选择为 IDM_SET_OUTPUT_SIGNAL。向 Command 消息添加一个函数，将其命名为 OnSetOutputSignal()，并按如下所示编辑代码。

```cpp
void CDiagramEngDoc::OnSetOutputSignal()
{
    // TODO: Add your command handler code here
    // CDiagramEng (start)
    double dist; // Euclidean dist bw. block posn and point posn.
    double width; // block width
    CPoint blkPosn; // block posn.
    CPoint point; // local point var.
    CString sMsg; // main msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nDHelp = 0; // help context ID for the msg.
    list<CBlock*>::iterator it_blk; // iterator
    // Get the point at which the context menu was invoked
    point = m_pContextMenu; // init a local copy.
    // Print msg.
    //sMsg.Format("\nCDiagramEngDoc::OnSetOutputSignal()\npoint (x,y) = (%d,%d) \n", point.x, point.y);
    //AfxMessageBox(sMsg, nType, nDHelp);
}
```

