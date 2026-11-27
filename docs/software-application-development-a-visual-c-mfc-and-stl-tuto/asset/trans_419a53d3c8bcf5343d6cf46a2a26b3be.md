

![](img/6111abe16905abce988c6281cdf49178_471_0.png)

![](img/6111abe16905abce988c6281cdf49178_471_1.png)

图 18.2 块端口验证：(a) 验证模型前绘图阶段的断开块，以及 (b) 验证模型时，断开块的端口以较浅色调显示（运行程序时为红色）。

```cpp
int print_msg = 1; // print msg. flag
int tail_connected = 0; // tail connection status
// (0) disconnected, (1) connected
CPoint tail_pt; // connection tail point
CPort *from_port = NULL; // port from which connection emanates
CPort *to_port = NULL; // port to which connection is connected
CString sMsg; // string to be displayed
CString sMsgTemp; // temp msg.
UINT nType = MB_OK; // style of msg. box
UINT nIDHelp = 0; // help context ID for the msg.
```

```cpp
list<CBlock*>::iterator it_blk; // block iterator
list<CConnection*>::iterator it_con; // connection iterator
list<CConnection*>::iterator it_con2; // connection iterator of nested loop;
list<CPoint*>::iterator it_pt; // point iterator
vector<CPort*>::iterator it_port; // port iterator
CDiagramEngDoc* pDoc = GetDocumentGlobalFn(); // declare pDoc to be a ptr to CDiagramEngDoc.

// -- CLEAR CONNECTION LIST THAT RECORDS ERRORS, BUT DON'T DELETE WHAT THE CONTAINED POINTERS POINT AT.
m_lstConnectionError.clear();

// -- ITERATE THROUGH ALL CONNECTIONS
for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
{
    // Init. the connected state, for the current connection, to disconnected.
    head_connected = 0;
    tail_connected = 0;

    // Get connection reference from and to ports
    from_port = (*it_con)->GetRefFromPort();
    to_port = (*it_con)->GetRefToPort();

    // -- ITERATE THROUGH ALL BLOCKS
    for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
    {
        // Get vector of input and output ports
        vector<CPort*> vec_input_ports = (*it_blk)->GetVectorOfInputPorts();
        vector<CPort*> vec_output_ports = (*it_blk)->GetVectorOfOutputPorts();

        // -- ITERATE THROUGH VECTORS OF PORTS
        for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.end(); it_port++)
        {
            if(to_port == (*it_port))
            {
                head_connected = 1;
                break; // break from it_port
            }
        }// end it_port

        for(it_port = vec_output_ports.begin(); it_port != vec_output_ports.end(); it_port++)
        {
            if(from_port == (*it_port))
            {
                tail_connected = 1;
                break; // break from it_port
            }
        }// end it_port

        if((head_connected == 1) && (tail_connected == 1))
        {
            break; // break from it_blk
        }
    }// end it_blk

    // -- CHECK THAT THE CONNECTION TAIL POINT IS CONNECTED TO ANOTHER CONNECTION'S BEND POINT
    tail_pt = (*it_con)->GetConnectionPointTail();
    // current connection's tail point
    for(it_con2 = m_lstConnection.begin(); it_con2 != m_lstConnection.end(); it_con2++)
    {
        // Other connection's bend points list
        list<CPoint>& bendPtsList = (*it_con2)->GetConnectionBendPointsList();
        for(it_pt = bendPtsList.begin(); it_pt != bendPtsList.end(); it_pt++)
        {
            if(tail_pt == *it_pt) // if primary connection's tail point is on another connection's bend point
            {
                tail_connected = 1;
                break; // break from it_pt
            }
        } // end it_pt

        if(tail_connected == 1)
        {
            break; // break from NESTED it_con2
        }
    } // end it_con (nested)

    // -- IF CONNECTION DISCONNECTED, ADD IT TO THE ERROR LIST
    if((head_connected == 0) || (tail_connected == 0))
    {
        // Set error flag, cnt, and record
        error = 1;
        n_discon++;
        m_lstConnectionError.push_back(*it_con);
    } // end it_con

    // -- SET THE MODEL STATUS FLAG AND REDRAW DOC
    if(error == 1)
    {
        // Mark the document as changed, and then redraw.
        SetModelStatusFlag(1); // model status flag = 1, => a port disconnection error
        pDoc->SetModifiedFlag(TRUE); // prompt the user to save
        pDoc->UpdateAllViews(NULL); // this fn calls OnDraw to redraw the system model.
    }

    // -- PRINT ERROR MSG.
    if((print_msg == 1) && (n_discon > 0))
    {
        sMsgTemp.Format("\n WARNING!: Connection error.\n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("\n Total no. of disconnected connections = %d.", n_discon);
        sMsg += sMsgTemp;
        AfxMessageBox(sMsg, nType, nIDHelp);
    }
    return error;
}
```

开发者会注意到使用了一个“错误连接”列表，即“m_lstConnectionError”：这是一个指向CConnection的指针列表，记录当前处于断开连接状态的连接。因此，向CSystemModel类添加一个私有成员变量，用于记录断开的连接，类型为“list<CConnection*>”，名称为“m_lstConnectionError”。向CSystemModel类添加一个公共访问器函数，通过引用获取连接列表，原型为：list<CConnection*> &GetConnectionListError(void)，并按如下所示编辑该函数。

```cpp
list<CConnection*> &CSystemModel::GetConnectionListError()
{
    // Return the connection list by reference
    return m_lstConnectionError;
}
```

开发者还会注意到，这个记录错误的连接列表在每次进入函数时以及在ValidateModel()函数的模型验证阶段结束时，通过调用“m_lstConnectionError.clear()”来清空。这是必要的，因为在每次模型验证时，列表应仅记录断开的连接。还要注意，并未执行“delete *it_con” followed by “m_lstConnectionError.erase(it_con)”来清空列表，因为这样做会删除系统模型的实际连接对象。此外，如果在模型验证阶段结束时未调用clear()，并且用户从模型图中删除了先前断开的连接，那么“m_lstConnectionError”将指向一个不再存在的Connection对象，程序将崩溃。因此，列表“m_lstConnectionError”必须在模型验证阶段结束时及时清空。

现在，断开的连接，即列表“m_lstConnectionError”中记录的“错误连接”，需要以红色绘制，以便用户轻松识别。需要对程序进行各种更改，这些更改会影响现有函数，并在以下各节中介绍。

## 18.3 需要进行的更改以绘制正确颜色

用于绘制连接的颜色最初是在特定的绘图函数本身中设置的，即DrawConnection()和DrawArrowHead()，使用如下所示的熟悉代码。

```cpp
// Create the pen
CPen lpen(PS_SOLID, pen_width, pen_color);
// Select the pen as the drawing obj.
// The value returned by SelectObject() is a ptr to the obj. being replaced, i.e. an old-pen-ptr.
CPen *pOldPen = pDC->SelectObject(&lpen);
```

现在，钢笔属性（即样式、宽度和颜色）的设置应在DrawSystemModel()函数中执行，即在函数调用树中更高的位置，而不是在DrawSystemModel()调用的各种函数中执行。然后，根据要绘制的内容（例如，已连接的连接与断开的连接），可以更改钢笔属性，指向类设备上下文的指针“pDC”将反映这些更改。因此，需要进行以下一般更改，具体细节将在后续各节中提供：

- 1. 修改CSystemModel::DrawSystemModel()函数以设置正确的钢笔。
- 2. 根据DrawSystemModel()函数中所做的更改，修改CConnection::DrawConnection()函数。
- 3. 修改CConnection::DrawArrowHead()函数，以从指向CDC的指针“pDC”中提取钢笔颜色。

### 18.3.1 修改CSystemModel::DrawSystemModel()函数

通过引入局部变量并按如下代码创建钢笔来修改CSystemModel::DrawSystemModel()函数，确保在函数结束时重置之前的钢笔。此外，需要一个新的for循环来遍历“错误连接”，即列表“m_lstConnectionError”中记录的断开连接。在此循环之前创建第二个钢笔，其“pen_color”值设置为ModelErrorPenColor()函数中设置的值，即红色，因为这是模型验证阶段且正在报告连接错误。

```cpp
void CSystemModel::DrawSystemModel(CDC *pDC)
{
    // Iterates through the SystemModel lists drawing the stored entities.
    int pen_color = RGB(0,0,0); // White = RGB(255,255,255), Black = RGB(0,0,0);
    int pen_width = 1; // thin 1
    CString sMsg; // main msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.
    // -- SET UP THE PEN AND pDC
    // Create the pen
    CPen iPen(PS_SOLID, pen_width, pen_color);
    // Select the pen as the drawing obj.
    // The value returned by SelectObject() is a ptr to the obj. being replaced, i.e. an old-pen-ptr.
    CPen *pOldPen = pDC->SelectObject(&iPen);
    // -- DRAW BLOCKS
    list<CBlock*>::iterator it_blk; // local iterator
    list<CBlock*> blk_list; // local block list
    blk_list = GetBlockList();
    // Check size of block list
    //sMsg.Format("\n CSystemModel::DrawSystemModel(), size = %d\n", blk_list.size());
    //AfxMessageBox(sMsg, nType, nIDHelp);
}
```

