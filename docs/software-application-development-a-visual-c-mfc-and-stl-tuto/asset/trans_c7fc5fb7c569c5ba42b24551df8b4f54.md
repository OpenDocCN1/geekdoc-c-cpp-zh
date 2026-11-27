

```cpp
if(valid)
{
    // Attempt snapping of connection end points to ports or
    // bend points
    GetDocument()->SnapConnectionEndPointsAfterInitialConstruction();
}

// Make the document redraw itself using either Invalidate(TRUE)
// or UpdateAllViews(NULL)
// Invalidate(TRUE);
GetDocument()->UpdateAllViews(NULL);

// Release the capture so other apps. can have access to the
mouse.
ReleaseCapture();
}

// DiagramEng (end)

CView::OnLButtonUp(nFlags, point);
}
```

如果绘制的连接长度不合适，则有效标志为"0"，否则为"1"，随后会对新构建的连接对象的端点尝试进行吸附。

其次，开发者会注意到对AddConnection()函数返回值("valid")采取的条件操作("if(valid)")。因此，在CSystemModel::AddConnection()函数返回一个值以指示绘制的连接是否有效（即是否足够长以被视为预期的连接对象）之后，如下文所示。新的原型为int CSystemModel::AddConnection (CPoint ptFrom, CPoint ptTo)，并需在"SystemModel.h"头文件中进行更新。

```cpp
int CSystemModel::AddConnection(CPoint ptFrom, CPoint ptTo)
{
    int valid = 0; // validity of connection: (0) not long enough,
                   // (1) long enough
    double con_length; // length of connection
    double dDeltaLength; // std dev delta length
    double min_length; // min connection length
    CString sMsg; // main msg string
    CString sMsgTemp; // temp msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.

    // Print msg.
    //sMsg.Format( "\n CSystemModel::AddConnection(), from (%d,%d) to
    // (%d,%d)\n", ptFrom.x, ptFrom.y, ptTo.x, ptTo.y);
    //AfxMessageBox(sMsg, nType, nIDhelp);

    // Set min length
    dDeltaLength = GetDocumentGlobalPtr()->GetDeltaLength();
    min_length = 0.5*dDeltaLength;

    // Check to make sure that connection is greater than the rqd. min.
    // connection length.
    con_length = sqrt(pow((ptFrom.x - ptTo.x),2) +
    pow((ptFrom.y - ptTo.y),2));

    if(con_length < min_length)
    {
        sMsgTemp.Format("\n CSystemModel::AddConnection() \n");
        sMsg += sMsgTemp;
        sMsgTemp.Format("Connection line from point (%d, %d) to point
        (%d, %d) \n", ptFrom.x, ptFrom.y, ptTo.x, ptTo.y);
        sMsg += sMsgTemp;
        sMsgTemp.Format("Connection length = %lf < %lf = min_length. \n",
        con_length, min_length);
        sMsg += sMsgTemp;
        sMsgTemp.Format("Add new connection >= min_length.\n");
        sMsg += sMsgTemp;
        //AfxMessageBox(sMsg, nType, nIDhelp);
        valid = 0; // connection not long enough
        return valid;
    }
    else
    {
        valid = 1; // connection long enough
        // Create a new CConnection obj.
        CConnection *pCon = new CConnection(ptFrom, ptTo);
        // Add the new connection to the connection list
        m_listConnection.push_back(pCon);
        // Get a ptr. to the doc. to call the CDocument member fn.
        SetModifiedFlag(), and mark the doc. as modified (TRUE).
        GetDocumentGlobalPtr()->SetModifiedFlag(TRUE);
    }
    return valid;
}
```

第三，将SnapConnectionEndPointsAfterInitialConstruction()函数添加到CDiagramEngDoc类中，原型为void CDiagramEngDoc::SnapConnectionEndPointsAfterInitialConstruction(void)。按所示编辑该函数，以遍历连接列表并尝试将端点吸附到端口和折点上。

```cpp
void CDiagramEngDoc::SnapConnectionEndPointsAfterInitialConstruction()
{
    int modified = 0; // flag indicating whether drawing is
    CPoint head_pt; // connection head point
    CPoint tail_pt; // connection tail point
    CPoint *from_point = NULL; // connection from point
    CPort *from_port = NULL; // connection from port
    CPort *to_port = NULL; // connection to port
    list<CConnection*>::iterator it_con;
    list<CConnection*> con_list = GetSystemModel()->GetConnectionList();
    // -- ITERATE THROUGH SYSTEM MODEL'S CONNECTION LIST
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // Get tail and head points of connection
        tail_pt = (*it_con)->GetConnectionPointTail();
        head_pt = (*it_con)->GetConnectionPointHead();

        // CHECK TO SNAP TAIL POINT TO PORT
        if ((*it_con)->GetRefFromPort() == NULL) // If not already a ref_to port
        {
            from_port = SnapConnectionTailPointToPort(tail_pt);
            // tail_pt passed by ref. and may be updated.
            if (from_port != NULL)
            {
                (*it_con)->SetRefFromPort(from_port);
                modified = 1;
            }
        }
        (*it_con)->SetConnectionPointTail(tail_pt);

        // CHECK TO SNAP TAIL POINT TO BEND POINT
        if ((*it_con)->GetRefFromPoint() == NULL) // If not already a ref_to port
        {
            from_point = SnapConnectionTailPointToBendPoint(tail_pt);
            // tail_pt passed by ref. and may be updated.
            if (from_point != NULL)
            {
                (*it_con)->SetRefFromPoint(from_point);
                modified = 1;
            }
        }
        (*it_con)->SetConnectionPointTail(tail_pt);

        // CHECK TO SNAP HEAD POINT TO PORT
        if ((*it_con)->GetRefToPort() == NULL) // If not already a ref_to port
        {
            to_port = SnapConnectionHeadPointToPort(head_pt); // head_pt passed by ref. and may be updated.
            if (to_port != NULL)
            {
                (*it_con)->SetRefToPort(to_port);
                modified = 1;
            }
        }
        (*it_con)->SetConnectionPointHead(head_pt);
    } // end for
    // Set flags
    if (modified)
    {
        //SetModifiedFlag(TRUE); // DO NOT SET MODIFIED TO TRUE SINCE IT IS UNNECESSARY AND INTERFERES WITH OTHER FNS
        UpdateAllViews(NULL); // indicate that sys. should redraw.
    }

    return;
}
```

SnapConnectionEndPointsAfterInitialConstruction()遍历连接列表，并尝试执行以下吸附操作：(1)将连接的尾点吸附到输出端口，(2)将连接的尾点吸附到现有连接上的折点，(3)将连接的头点吸附到输入端口。三个条件子句测试相关端点是否具有"源端口"、"源点"或"目标端口"，如果没有，则执行到所需端口或点的吸附，并设置连接的状态。

现在用户可以直接在一个操作中绘制连接不同模块端口的连接，并且可以让连接的尾点直接吸附到现有的折点上；唯一的要求是端点与要吸附到的端口或折点足够接近。

## 8.7 带有附加连接的块的删除

先前关于删除带有折点的连接线（其他连接可能附加于这些折点）的讨论涉及DeleteConnection()函数，该函数遍历系统模型的连接列表，并调用DisconnectTailPointsFromBendPoints()以断开附加到要删除的主连接对象折点上的连接的尾点。在后一个函数中，会遍历主连接对象的折点列表，并调用DisconnectTailPointsFromBendPoint()，将附加连接的引用源点设置为NULL，从而使尾点与将在删除其父级（主连接）时被删除的折点解除关联。

```cpp
int CDiagramEngDoc::DeleteBlock()
{
  ...
  // Delete the item in the list
  if(delete_blk == 1)
  {
    // Delete block
    delete it_er; // delete actual block pointed to by it_er
    blk_list.erase(it_er); // delete element at offset it_er in list
    // (that held the block)
    count = m_SystemModel.GetBlockList().size();
    //sMsg.Format("\n CDiagramEngDoc::DeleteBlock(), size = %d\n",
    count);
    //AfxMessageBox(sMsg, nType, nIDhelp);
  }
  ...
}
```

但是，如果连接的头点或尾点（即端点）已连接到块的输入或输出端口，则在这些连接对象的引用目标端口和引用源端口变量重新赋值为NULL之前，需要先删除块。先前的代码随后按如下所示进行修改（加粗部分），以调用DisconnectEndPointsFromPorts()函数，传入一个指向CBlock的指针（如果要删除块，则"it_er"被赋值为"it_blk"），从而断开连接对象的头点和尾点（端点）与其可能关联的块端口之间的连接。

```cpp
int CDiagramEngDoc::DeleteBlock()
{
  ...
  // Delete the item in the list
  if(delete_blk == 1)
  {
    // Dereference block's ports (allowing previously connected
    connections to be reassigned to new ports)
    DisconnectEndPointsFromPorts(*it_er);
```

