```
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

```
int CDiagramEngDoc::DeletePort()
{
	int port_flag = 0			// flag indicating whether port
	properties were changed
	double blk_width;			// block width
	double sign_width;		// port sign width
	CPoint point = m_ptContextMenu;	// point at which context menu
	was activated
	CPoint sign_posn;			// sign position
	CString sMsg;			// main msg string
	UINT nType = MB_OK;			// style of msg. box
	UINT nIDhelp = 0;			// help context ID for the msg.
	list<CBlock*>::iterator it_blk;	// block iterator
	list<CConnection*>::iterator it_con;	// connection iterator
	vector<CPort*>::iterator it_port;	// port iterator

	// Get connection list
	list<CConnection*>& con_list = GetSystemModel().GetConnectionList();
```