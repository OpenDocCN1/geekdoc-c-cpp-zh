

```cpp
if (n_inputs < 2)
{
    sMsgTemp.Format( "\n CDivideBlock::BlockDlgWndParameter
    Input() \n" );
    sMsgSum += sMsgTemp;
    sMsgTemp.Format( " No. of input ports = %d\n", n_inputs );
    sMsgSum += sMsgTemp;
    sMsgTemp.Format( " Two or more input ports are required!\n" );
    sMsgSum += sMsgTemp;
    AFxMessageBox( sMsgSum, nType, nIDhelp );
    sMsgMsg.Format( "" ); // reset the msg since within a
    while loop
}
```

```cpp
// Reset ports
ResetInputPorts( m_iNMultiplyInputs, m_iNDivideInputs );
ResetOutputPorts();
}
```

```cpp
void CSumBlock::BlockDlgWndParameterInput()
{
    int n_inputs = 0; // number of input ports
    CString sMsgSum; // string to be displayed
    CString sMsgTemp; // temp string msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.

    // Create a dialog object. of class CSumBlockDialog : public CDialog
    CSumBlockDialog oDlg;

    // Update the sign count since a port may have been deleted
    UpdateSignCount();

    // Set the dialog class var using the block class var
    oDlg.m_iNAddInputs = m_iNAddInputs;
    oDlg.m_iNSubtractInputs = m_iNSubtractInputs;

    // While less than two input ports get user input
    while (n_inputs < 2)
    {
        // Return val of DoModal() fn of ancestor class CDialog is
        // checked to determine which btn was clicked.
        if (oDlg.DoModal() == IDOK)
        {
            // Assign CSumBlockDialog variable values to CSumBlock
            // variable values.
            m_iNAddInputs = oDlg.m_iNAddInputs;
            m_iNSubtractInputs = oDlg.m_iNSubtractInputs;

            // Print msg with variable value.
            // sMsg.Format( "\n CSumBlock::BlockDlgWndParameterInput() ),
            m_iNAddInputs, m_iNSubtractInputs );
            m_iNAddInputs, m_iNSubtractInputs );
        } // AfxMessageBox( sMsg, nType, nIDhelp );

        // Check input for correctness and warn user if appropr.
        n_inputs = m_iNAddInputs + m_iNSubtractInputs;
    }
```

```cpp
if (n_inputs < 2)
{
    sMsgTemp.Format( "\n CSumBlock::BlockDlgWndParameter
    Input( ) \n" );
    sMsg += sMsgTemp;
    sMsgTemp.Format( " No. of input ports = %d\n", n_inputs );
    sMsg += sMsgTemp;
    sMsgTemp.Format( " Two or more input ports are required!\n" );
    sMsg += sMsgTemp;
    AfxMessageBox( sMsg, nType, nIDHelp );
    sMsg.Format( "" ); // reset the msg since within a while loop
}
// Reset ports
ResetInputPorts( m_nInAddInputs, m_nInSubtractInputs );
ResetOutputPorts( );
}
```

现在运行程序时，用户可以将连接附加到端口，然后删除端口，导致连接分离，如图 15.9 所示。

![](img/6111abe16905abce988c6281cdf49178_435_0.png)

![](img/6111abe16905abce988c6281cdf49178_435_1.png)

![](img/6111abe16905abce988c6281cdf49178_435_2.png)

![](img/6111abe16905abce988c6281cdf49178_435_3.png)

图 15.9 端口删除：(a) 附加了连接的除法块。(b) 删除端口导致连接分离。(c) 显示更新后输入计数的除法块参数输入对话框。(d) 使用块参数输入对话框窗口后端口自动重新对齐。

# 15.9 摘要

端口属性的设置涉及指定块端口的数量，以及（如果适用）它们的位置、方向和符号类型。

为除法块和求和块添加了功能，允许用户更改特定符号类型（"x"、"y"、"+"、"-"）的输入端口数量，涉及函数 ResetInputPorts()、ResetOutputPorts() 和 CalculatePortPositionAngles()，其中重置方法从 BlockDlgWndParameterInput() 函数调用。

块端口的绘制（取决于其连接状态）使用 CBlock 方法实现：DrawBlockPorts() 和 CheckPortConnection。

端口符号的绘制（将放置在除法块和求和块端口旁边）使用 CPort 方法执行：DrawPortSign() 和 CalculatePortSignPosition()。

特定端口属性的设置涉及向 CBlock 类添加 SetBlockPortProperties() 函数，该函数调用虚函数 CBlock::SetProperties()，以便由除法块和求和块类重写。

向项目添加了端口属性对话框资源，并在 SetPortProperties() 函数中创建其实例，以接受用户指定的端口属性。

此外，CPortPropertiesDialog() 构造函数已修改，以包含一个类似标志的变量，用于初始化端口属性对话框控件。

最后，通过扩展 CDiagramEngDoc 类的 OnDeleteItem() 函数并添加 DeletePort() 方法，实现了端口的删除。

# 16 基于键的项目移动

## 16.1 简介

DiagramEng 应用程序的绘图功能允许块通过连接对象相互连接，连接对象的头部和尾部点分别附加到块的输入端口和输出端口。

然而，目前，块和弯点的微调以按需对齐图表只能使用鼠标进行，这很麻烦：没有键盘字符输入可以协助用户。

因此，需要一个名为“精细移动”的新上下文菜单项，它应允许箭头键（左、“←”、右、“→”、上、“↑”和下、“↓”）控制图表实体（即块或连接弯点）以每次一个像素的增量移动。

有关实现此功能的主题如下所列，具体详情将在后续章节中介绍。

- 1. 向上下文菜单添加“精细移动项目”条目。
- 2. 向 CDiagramEngDoc 类添加成员。
- 3. 编辑 CDiagramEngView::OnKeyDown() 函数。
- 4. 添加 FineMoveItem() 函数。
- 5. 添加 FineMoveBlock() 函数。
- 6. 添加 FineMoveConnectionBendPoint() 函数。
- 7. 精细移动过程控制流。

## 16.2 向上下文菜单添加精细移动项目条目

需要向上下文菜单添加一个新条目，以允许图表实体的精细移动。

因此，导航到菜单设计器并选择 ID 为 IDR_CONTEXT_MENU 的上下文菜单。

将菜单列表底部的空白条目（即“设置属性”下方的条目）拖动并放置在“删除分组项目”和“插入弯点”之间（按菜单条目首字母顺序排列）。

添加表 16.1 中以粗体显示的菜单条目，包括 ID、标题和提示。

现在需要为新的“精细移动项目”条目添加功能，以初始化交互过程的状态。

因此，调用类向导（忽略“添加类”对话框窗口并按取消），选择类名为 CDiagramEngDoc，并选择对象 ID 为 IDM_FINE_MOVE_ITEM。

为 COMMAND 消息添加一个事件处理函数，将其命名为 OnFineMoveItem()，并按照以下程序所示编辑代码，以初始化一个待添加的类似标志的成员变量，表示精细移动状态。

```cpp
void CDiagramEngDoc::OnFineMoveItem()
{
    // TODO: Add your command handler code here

    // DiagramEng (start)

    // Set the member var. flag concerning fine movement
    m_iFineMoveFlag = 1;

    // DiagramEng (end)
}
```

| ID | 标题 | 提示 |
|---|---|---|
| IDM_DELETE_ITEM | &删除项目 | 删除选定的项目\n删除选定的项目 |
| IDM_EDIT_DELETE_GROUPED_ITEMS | 删除&分组项目 | 删除矩形框内的项目\n删除分组项目 |
| IDM_FINE_MOVE_ITEM | &精细移动项目 | 项目的精细移动\n项目的精细移动 |
| IDM_INSERT_BEND_POINT | &插入弯点 | 插入弯点\n插入弯点 |
| IDM_SET_ITEM_PROPERTIES | &设置属性 | 设置项目属性\n设置项目属性 |

## 16.3 向 CDiagramEngDoc 类添加成员

类似标志的成员变量“m_iFineMoveFlag”设置为“1”，表示通过选择上下文菜单条目“精细移动项目”而启动的项目精细移动当前处于活动状态。

这使得 CDiagramEngView 类中待完成的 OnKeyDown() 函数能够正确处理用于项目移动的键盘输入。

因此，向 CDiagramEngDoc 类添加一个名为“m_iFineMoveFlag”的私有整数成员变量。

在 CDiagramEngDoc 类构造函数中将此变量初始化为“0”（如粗体所示）：“0”表示无法发生精细移动操作；大于“0”的数字表示可以发生此类操作。

```cpp
CDiagramEngDoc::CDiagramEngDoc()
{
    // TODO: add one-time construction code here
    // DiagramEng (start)
    m_iKeyFlagTrack = 0;
    m_iFineMoveFlag = 0;
    m_iRubberBandCreated = 0;
    m_dDeltaLength = 50.0;
    // DiagramEng (end)
}
```

现在需要访问器方法来设置和检索成员变量“m_iFineMoveFlag”的值。

因此，向 CDiagramEngDoc 类添加两个公共成员函数，具有以下声明和定义。

- 1. void SetFineMoveFlag(int fine_move_flag)
- 2. int GetFineMoveFlag(void) const

```cpp
void CDiagramEngDoc::SetFineMoveFlag(int fine_move_flag)
{
    // Set the member var.
    m_iFineMoveFlag = fine_move_flag;
}
int CDiagramEngDoc::GetFineMoveFlag() const
{
    // Return the member var.
    return m_iFineMoveFlag;
}
```

