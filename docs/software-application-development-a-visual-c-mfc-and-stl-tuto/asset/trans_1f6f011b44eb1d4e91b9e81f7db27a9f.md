

![](img/6111abe16905abce988c6281cdf49178_429_0.png)

![](img/6111abe16905abce988c6281cdf49178_429_1.png)

![](img/6111abe16905abce988c6281cdf49178_429_2.png)

![](img/6111abe16905abce988c6281cdf49178_429_3.png)

![](img/6111abe16905abce988c6281cdf49178_429_4.png)

图 15.8 端口属性设置：(a) 默认状态下的分块；(b) 使用端口属性对话框窗口更改端口位置、方向和符号；(c) 显示更新后端口的分块；(d) 显示更新后输入计数的分块参数输入对话框窗口；以及 (e) 使用分块参数输入对话框窗口后端口的自动重新对齐（此处用于增加端口计数）。

## 15.8 删除端口

上下文菜单中的“Delete Item”条目允许用户删除块、连接折点和整个连接对象。但是，还应允许用户通过单击端口旁的端口符号，或在没有符号的情况下单击块内部端口旁的位置来删除单个端口。因此，将以粗体显示的代码添加到 CDiagramEngDoc 类现有的 OnDeleteItem() 函数中，将 DeletePort() 的调用置于 DeleteConnection() 之前，因为连接头或尾点可能连接到端口，且意外删除连接对象产生的不良影响大于删除端口。

```cpp
void CDiagramEngDoc::OnDeleteItem()
{
	// TODO: Add your command handler code here

	// DiagramEng (start)
	int item_deleted = 0;

	// Delete a block
	item_deleted = DeleteBlock();
	if(item_deleted == 1)
	{
		return;
	}

	// Delete a block port
	item_deleted = DeletePort();
	if(item_deleted == 1)
	{
		return;
	}

	// Delete a connection bend point
	item_deleted = DeleteConnectionBendPoint();
	if(item_deleted == 1)
	{
		return;
	}

	// Delete a connection line
	item_deleted = DeleteConnection();
	if(item_deleted == 1)
	{
		return;
	}

	// DiagramEng (end)
}
```

向 CDiagramEngDoc 类添加一个新的公共成员函数，原型为 int DeletePort(void)，并按如下编辑代码：

```cpp
int CDiagramEngDoc::DeletePort()
{
	int port_flag = 0;		// flag indicating whether port
	// properties were changed
	double blk_width;			// block width
	double sign_width;		// port sign width
	CPoint point = m_ptContextMenu;	// point at which context menu
	// was activated
	CPoint sign_posn;			// sign position
	CString sMsg;			// main msg string
	UINT nType = MB_OK;			// style of msg. box
	UINT nIDhelp = 0;			// help context ID for the msg.
	list<CBlock*>::iterator it_blk;	// block iterator
	list<CConnection*>::iterator it_con;	// connection iterator
	vector<CPort*>::iterator it_port;	// port iterator

	// Get connection list
	list<CConnection*>& con_list = GetSystemModel().GetConnectionList();

	// Get a copy of the blk_list in the system model
	list<CBlock*> &blk_list = GetSystemModel().GetBlockList();

	// -- ITERATE THROUGH BLOCK LIST
	for (it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
	{
		// Get block and sign properties
		blk_width = (*it_blk)->GetBlockShape().GetBlockWidth();
		sign_width = 0.1*blk_width;

		// Get vec of input ports
		vector<CPort*> &vec_input_ports =
		(*it_blk)->GetVectorOfInputPorts();

		// -- DELETE PORTS FROM BLOCKS WITH > 2 INPUT PORTS ONLY,
		// i.e. SUM and DIVIDE blocks
		if (vec_input_ports.size() > 2)
		{
			// -- ITERATE THROUGH INPUT PORTS
			it_port = vec_input_ports.begin();
			while (it_port != vec_input_ports.end())
			{
				sign_posn = (*it_port)->GetPortSignPosition();

				// If the point is upon the current port sign
				if ((abs(point.x - sign_posn.x) <= sign_width*0.5) &&
				(abs(point.y - sign_posn.y) <= sign_width*0.5))
				{
					// Iterate through connection list
					for (it_con = con_list.begin(); it_con != con_list.end(); it_con++)
					{
						// If a connection is attached to this port
						if ((*it_con)->GetRefToPort() == *it_port)
						{
							// Disconnect the connection object from
							// the port
							DisconnectEndPointFromPort(*it_port);
						}
					}

					// Delete port
					delete *it_port; // delete actual port pointed to by
					// it_port
					it_port = vec_input_ports.erase(it_port); // delete
					// element at offset it_port in vec (that held
					// the port)

					// Delete only one port per block then exit while loop
					port_flag = 1;
					break;
				}
				else
				{
					it_port++;
				}
			} // end it_port
		}

		// Check port_flag to exit it_blk loop
		if(port_flag == 1)
		{
			break;
		}

		/* -- VECTOR OF OUTPUT PORTS
		vector<CPort*> &vec_output_ports =
			(*it_blk)->GetVectorOfOutputPorts(); // vector of output ports

		// Iterate through vec of input ports
		it_port = vec_output_ports.begin();
		while(it_port != vec_output_ports.end())
		{
			sign_posn = (*it_port)->GetPortSignPosition();
			// If the point is upon the current port sign
			if((abs(point.x - sign_posn.x) <= sign_width*0.5) &&
				(abs(point.y - sign_posn.y) <= sign_width*0.5))
			{
				// Iterate through connection list
				for(it_con = con_list.begin(); it_con != con_list.end();
					it_con++)
				{
					// If a connection is attached to this port
					if((*it_con)->GetRefFromPort() == *it_port)
					{
						// Disconnect the connection object from the port
						DisconnectEndPointFromPort(*it_port);
					}
				}

				// Delete port
				delete *it_port; // delete actual port pointed to by
				// it_port
				it_port = vec_output_ports.erase(it_port); // delete element at offset it_port in vec that held the port
				// Delete only one port per block then exit while loop.
				port_flag = 1;
				break;
			}
			else
			{
				it_port++;
			}
		}// end it_port
		*/
		// Check port_flag to exit it_blk loop
		if(port_flag == 1)
		{
			break;
		}// end it_blk
	}

	return port_flag;
}
```

DeletePort() 函数遍历块列表，并检查调用上下文菜单的点是否足够靠近某个输入端口；如果是，则分离可能附加到该端口的任何连接，并从向量中删除该端口。开发者会注意到，有关删除输出端口的部分已被注释掉（暂时如此），因为不应从拥有输出端口的块中删除输出端口。如果未来确实需要，可以通过简单地删除注释来更改此行为。

此外，如果从分块或求和块中删除了端口，则必须在随后通过上下文菜单中的“Set Properties”条目设置块属性之前（特别是通过 BlockDlgWndParameterInput() 函数以编程方式）更新乘法和除法，或加法和减法符号的计数。因此，如下所示，将 UpdateSignCount() 函数调用（以粗体显示）添加到 CDivideBlock 和 CSumBlock 类的 BlockDlgWndParameterInput() 函数中。这将在块属性对话框窗口中显示正确数量的相关符号类型。

```cpp
void CDivideBlock::BlockDlgWndParameterInput()
{
	int n_inputs = 0; // number of input ports
	CString sMsg; // string to be displayed
	CString sMsgTemp; // temp string msg.
	UINT nType = MB_OK; // style of msg. box
	UINT nIDhelp = 0; // help context ID for the msg.

	// Create a dialog object of class CDivideBlockDialog : public
	// CDialog
	CDivideBlockDialog odlg;

	// Update the sign count since a port may have been deleted
	UpdateSignCount();

	// Set the dialog class vars using the block class vars
	odlg.m_iMultType = m_iMultType;
	odlg.m_nIDivideInputs = m_nIDivideInputs;
	odlg.m_nIMultiplyInputs = m_nIMultiplyInputs;

	// While less than two input ports get user input
	while (n_inputs < 2)
	{
		// Return val of DoModal() fn of ancestor class CDialog is
		// checked to determine which btn was clicked.
		if (odlg.DoModal() == IDOK)
		{
			// Assign CDivideBlockDialog variable values to CDivideBlock
			// variable values.
			m_nIDivideInputs = odlg.m_nIDivideInputs;
			m_nIMultiplyInputs = odlg.m_nIMultiplyInputs;
			m_iMultType = odlg.m_iMultType;

			// Print msg with variable value.
			//sMsg.Format("\n CDivideBlock::BlockDlgWndParameterInput(),
			//         m_iMultType = %d\n", m_iMultType);
			//AfxMessageBox(sMsg, nType, nIDhelp);
		}
	}
	// Check input for correctness and warn user if aprop.
	n_inputs = m_nIDivideInputs + m_nIMultiplyInputs;
}
```

