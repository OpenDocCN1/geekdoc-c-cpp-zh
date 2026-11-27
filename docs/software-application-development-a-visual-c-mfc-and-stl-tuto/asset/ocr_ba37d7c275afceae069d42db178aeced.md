```
pDoc->ConstructOutputBlock(); // automatically insert an
Output block (as an example)
}
AfxMessageBox(sMsg, nType, nDHelp); // msg. box
// Mark the document as changed, and then redraw given the
// insertion of new blocks above.
pDoc->SetModifiedFlag(TRUE); // prompt the user to save
pDoc->UpdateAllViews(NULL); // this fn calls OnDraw to redraw the
system model.
error = 1; // flag indicates that model has a block error
}
return error;
}
```

# 18.2.2 Validate Model Block Ports

The next function called by the ValidateModel() method is ValidateModelBlockPorts() as shown in the following. This function iterates through each block's vector of input and output ports and determines whether a connection is attached, and if not, a counter is incremented to record the total number of disconnected input and output ports, which is then displayed in a message to the user. In addition, the model status flag, "m_nModelStatusFlag", is set to "1", indicating that model validation is in progress and that an error occurred; in this case, a disconnected port was found.

```
int CSystemModel::ValidateModelBlockPorts()
{
int error = 0; // error in model
int n_in_dc = 0; // no. of disconnected inputs
int n_out_dc = 0; // no. of disconnected outputs
int port_connected; // port connection status (0) disconnected,
(1) connected
int print_msg = 1; // print msg. flag
CString sMsg; // string to be displayed
CString sMsgTemp; // temp msg.
UINT nType = MB_OK; // style of msg. box
UINT nIDHelp = 0; // help context ID for the msg.
list<CBlock*>::iterator it_blk; // block iterator
list<CConnection*>::iterator it_con; // connection iterator
vector<CPort*>::iterator it_port; // port iterator
CDiagramDoc* pDoc = GetDocumentGlobalFn(); // declare pDoc to be a
ptr to CDiagramEngDoc.
// -- ITERATE THROUGH BLOCK LIST
for(it_blk = m_lstBlock.begin(); it_blk != m_lstBlock.end(); it_blk++)
{
// Get vecs of input and output ports
vector<CPort*> vec_input_ports = (*it_blk)->GetVectorOfInputPorts();
vector<CPort*> vec_output_ports = (*it_blk)->GetVectorOfOutputPorts();
// -- CHECK CONNECTIVITY OF INPUT PORTS
for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.end(); it_port++)
{
port_connected = 0;
for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end(); it_con++)
```