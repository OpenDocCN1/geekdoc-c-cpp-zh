

通过 CalculatePortPosition() 函数计算端口位置，以确定端口相对于通用屏幕坐标系的位置。CBlock 和 CBlockShape 类也进行了扩展，以帮助正确构建派生块。提供了 CBlock 派生块构造函数示例，即 CConstantBlock 和 CSumBlock，展示了如何在将 CPort 对象添加到基于块的端口向量 "m_vecInputPorts" 和 "m_vecOutputPorts" 之前构建和设置它们。最后，端口的绘制涉及派生块的 DrawBlock() 方法调用基类 CBlock::DrawBlockPorts() 函数，该函数又遍历输入和输出端口的向量，调用 CPort::DrawPort() 来绘制箭头状端口。

## 5 构建连接

### 5.1 简介

连接对象用于在模型块之间连接和传输信号数据。连接涉及一个尾点和一个头点，包括一个指示信号流向的箭头。附录 B 展示了一个单文档界面应用程序，允许用户使用鼠标在屏幕上简单绘制带有箭头的线条。鼓励开发人员在开始本文介绍的用于扩展 DiagramEng 项目的开发之前，阅读此材料（该材料实际上基于 Chapman [1] 的工作）。

### 5.2 将连接添加到 DiagramEng 项目

连接的绘制已证明可用于结构简单的 Exp10 项目（见附录 B），涉及的主要类包括：CExp10App、CExp10Doc、CExp10View 和 CConnection。在 DiagramEng 项目中，CDiagramEngDoc 类包含一个类型为 CSysModel 的 "m_SystemModel" 对象，该对象本身包含连接列表 "list<CConnection*> m_lstConnection"；它还包含前面章节中讨论过的熟悉的块列表 "list<CBlock*> m_lstBlock"。因此，需要考虑一个额外的结构层级；即，Exp10 项目（附录 B）的 CExp10Doc 类中出现的一些函数将出现在 DiagramEng 项目的 CSysModel 类中，因为后者类直接将连接列表 "m_lstConnection" 作为成员对象。

将 CConnection 对象添加到 DiagramEng 项目的一般步骤列如下，具体详情将在后续章节中介绍。

- 1. 扩展 CConnection 类
- 2. 添加将连接添加到列表的函数
- 3. 添加获取连接列表的函数
- 4. 添加 OnButtonDown() 函数
- 5. 添加 OnMouseMove() 函数
- 6. 添加 OnButtonUp() 函数
- 7. 绘制连接
- 8. 生成并运行应用程序

### 5.2.1 扩展 CConnection 类

应扩展 CConnection 类以适应模型连接。将 CConnection 类现有的私有（double 类型）成员变量 "start_pt" 和 "end_pt" 分别更改为两个 CPoint 成员 "m_ptFrom" 和 "m_ptTo"。此外，向 CConnection 类添加一个新的公共构造函数，原型为 CConnection::CConnection(CPoint ptFrom, CPoint ptTo)，并按如下所示编辑该函数，以使用起始点和结束点 "ptFrom" 和 "ptTo" 构造 CConnection 对象。

```
CConnection::CConnection(CPoint ptFrom, CPoint ptTo)
{
    // Init. member vars.
    m_ptFrom = ptFrom;       // pt from which connection is drawn
    m_ptTo   = ptTo;         // pt to which connection is drawn
    m_pRefFromPort = NULL;   // from-port ref.
    m_pRefToPort   = NULL;   // to-port ref.
    m_pSignal = new CDoubleSignal; // contained ptr-to-CSignal init. to
                                   // NULL.
}
```

旁注：开发人员会注意到，目前正在创建一个新的基于 CSignal 的对象，并将其地址赋值给 "m_pSignal"。这可能会在以后发生变化，具体取决于最终用于信号传播目的的基于 CSignal 的类结构。

### 5.2.2 添加将连接添加到列表的函数

CConnection 对象需要存储在连接列表中，即 CSystemModel 类中存在的私有 "list<CConnection*> m_lstConnection"。因此，向 CSystemModel 类添加一个公共成员函数，以将连接添加到列表中，原型为 void CSystemModel::AddConnection(CPoint ptFrom, CPoint ptTo)，并按所示编辑该函数。

```
void CSystemModel::AddConnection(CPoint ptFrom, CPoint ptTo)
{
    CString sMsg;       // main msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0;   // help context ID for the msg.

    // Print msg.
    sMsg.Format("\n CSystemModel::AddConnection(), from (%d,%d) to (%d,%d)\n", ptFrom.x, ptFrom.y, ptTo.x, ptTo.y);
    //AfxMessageBox(sMsg, nType, nIDHelp);

    // Create a new CConnection obj.
    CConnection *pCon = new CConnection(ptFrom, ptTo);

    // Add the new connection to the connection list
    m_lstConnection.push_back(pCon);

    // Get a ptr. to the doc. to call the CDocument member fn.
    SetModifiedFlag(), and mark the doc. as modified (TRUE).
    GetDocument()->SetModifiedFlag(TRUE);
}
```

AddConnection() 函数使用接受两个 CPoint 参数的 CConnection 构造函数创建连接，并将其添加到连接列表 "m_lstConnection" 中。

### 5.2.3 添加获取连接列表的函数

向 CSystemModel 类添加一个公共成员函数，以按引用获取连接列表，原型为 list<CConnection*> &CSystemModel::GetConnectionList(void)。该函数的工作方式与 CSystemModel::GetBlockList() 方法类似。会出现警告 "Template declarations or definitions cannot be added"。因此，使用 "int" 返回类型，然后手动修改 "SystemModel.h" 中的函数原型声明和 "SystemModel.cpp" 中的定义，以按引用返回连接列表。按所示编辑该函数。

```
list<CConnection*> &CSystemModel::GetConnectionList()
{
    // Return the connection list by reference
    return m_lstConnection;
}
```

### 5.2.4 添加 OnLButtonDown() 函数

用户可以通过单击鼠标左键并移动鼠标指针，然后释放左键，在调色板上绘制连接。因此，这些事件应有关联的函数。要为左键按下事件添加功能，请调用 ClassWizard，选择 CDiagramEngView 作为类，WM_LBUTTONDOWN 作为事件消息，并添加事件处理函数，原型为：CDiagramEngView::OnLButtonDown(UINT nFlags, CPoint point)。按所示编辑该函数，以设置前一点 "m_ptPrevPos" 和原点 "m_ptOrigin"。

```
void CDiagramEngView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)
    // Capture the mouse so no other apps. can get it.
    SetCapture();
    // Save the pt that the cursor is at, upon left-button-down, i.e. init
    // member var with incoming CPoint var.
    m_ptPrevPos = point; // Init the prev. pt, to be used in
                         // OnMouseMove(), to the current point
    m_ptOrigin = point; // Init the origin of the ensuing line, to be
    // drawn in OnMouseMove(), to be the starting pt.
    // DiagramEng (end)
    CView::OnLButtonDown(nFlags, point);
}
```

开发人员会注意到，此函数使用成员变量 "m_ptPrevPos" 和 "m_ptOrigin"，这些变量将在随后的 OnMouseMove() 和 OnLButtonUp() 函数中使用。因此，将这两个私有 CPoint 成员变量添加到 CDiagramEngView 类中。

### 5.2.5 添加 OnMouseMove() 函数

现在为左键按下事件后发生的鼠标移动事件添加了功能。调用 ClassWizard，选择 CDiagramEngView 作为类，并为 WM_MOUSEMOVE 事件消息添加原型为 CDiagramEngView::OnMouseMove(UINT nFlags, CPoint point) 的事件处理函数：按如下所示编辑该函数。

```
void CDiagramEngView::OnMouseMove(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)

