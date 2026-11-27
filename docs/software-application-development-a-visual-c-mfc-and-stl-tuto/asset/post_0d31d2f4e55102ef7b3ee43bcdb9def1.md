
![](img/6111abe16905abce988c6281cdf49178_429_0.png)

![](img/6111abe16905abce988c6281cdf49178_429_1.png)

![](img/6111abe16905abce988c6281cdf49178_429_2.png)

![](img/6111abe16905abce988c6281cdf49178_429_3.png)

![](img/6111abe16905abce988c6281cdf49178_429_4.png)

FIGURE 15.8 Setting of port properties: (a) Divide block in the default state; (b) changing of port position, direction, and sign using the port properties dialog window; (c) Divide block displaying updated port; (d) Divide block parameter input dialog window showing updated input count; and (e) automatic realignment of ports after using the block parameter input dialog window (here to increase the port count).

## 15.8 DELETING PORTS

The Delete Item entry on the Context menu allows the user to delete blocks, connection bend points and whole connection objects. However, the user should also be allowed to delete individual ports by clicking either on the port sign beside the port, or in the absence of a sign, beside the port in the interior of the block. Hence, add the code shown in bold to the existing OnDeleteItem() function of the CDiagramEngDoc class, placing the call to DeletePort() prior to that of DeleteConnection(), since connection head or tail points may be connected to ports, and inadvertent deletion of a connection object would have a greater undesirable effect than the deletion of a port.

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

Add a new public member function to the CDiagramEngDoc class with the prototype, int DeletePort(void), and edit the code as follows:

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

The DeletePort() function iterates through the block list and checks whether the point at which the Context menu is invoked is sufficiently close to an input port; if so, any connection that may be attached to the port is detached and the port deleted from the vector. The developer will notice that the section concerning the deletion of output ports is commented out (for now), since output ports should not be deleted from blocks that possess them. This can be changed, in future, by simply removing the comments as desired, if in fact required.

In addition, if a port is deleted from a Divide or Sum block, then the count of the multiplication and division, or addition and subtraction signs, must be updated prior to subsequent setting of block properties, via the Set Properties entry on the Context menu, in particular, programmatically through the BlockDlgWndParameterInput() functions. Hence, add the function call to UpdateSignCount() as shown in bold to the BlockDlgWndParameterInput() functions of the CDivideBlock and CSumBlock classes as shown in the following. This will result in the correct number of the relevant sign type being displayed in the block properties dialog window.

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

