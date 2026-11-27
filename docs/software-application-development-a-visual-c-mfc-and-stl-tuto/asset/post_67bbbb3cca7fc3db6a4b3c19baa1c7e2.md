
```
// Delete block
delete it_er;
blk_list.erase(it_er); // delete actual block pointed to by it_er
                       // (that held the block)
count = m_SystemModel.GetBlockList().size();
// $msg.Format ("\n CDiagramEngDoc::DeleteBlock(), size = %d\n",
//              count);
AfxMessageBox(sMsg, nType, nIDHelp);
}
...
```

Hence, add a public member function to the CDiagramEngDoc class taking a pointer-to-CBlock argument with the prototype void DisconnectEndPointsFromPorts(CBlock *block), and edit it as shown in the following (note the plural "Ports" in the function name):

```
void CDiagramEngDoc::DisconnectEndPointsFromPorts(CBlock *block)
{
    vector<CPort*>::iterator it_port;
    // Get vector of input ports
    vector<CPort*> &vec_of_input_ports = block->GetVectorOfInputPorts();
    // Get vector of output ports
    vector<CPort*> &vec_of_output_ports = block->GetVectorOfOutputPorts();
    // Iterate through the vector of output ports
    for(it_port = vec_of_output_ports.begin(); it_port
        != vec_of_output_ports.end(); it_port++)
    {
        DisconnectEndPointFromPort(*it_port);
    }
    // Iterate through the vector of input ports
    for(it_port = vec_of_input_ports.begin(); it_port
        != vec_of_input_ports.end(); it_port++)
    {
        DisconnectEndPointFromPort(*it_port);
    }
}
```

In this function the vector of input and output ports are iterated over, and the function DisconnectEndPointFromPort() is called to disconnect the tail or head point associated with the pointer-to-CPort argument that is passed (note the singular "Port" used in the function name). Hence, add a public member function to the CDiagramEngDoc class taking the aforementioned pointer-to-CPort argument, i.e., void DisconnectEndPointFromPort(CPort *port), and edit the function as shown.

```
void CDiagramEngDoc::DisconnectEndPointFromPort(CPort *port)
{
    list<CConnection*>::iterator it_con;
    // Get the connection list
    list<CConnection*> &con_list = GetSystemModel().GetConnectionList();
    // MUST BE A REFERENCE!
    // Iterate through the connections
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
    // If the connection end point was attached to the block's port.
    if((*it_con)->GetRefFromPort() == port)
    {
        // Set the ref from port to NULL
        //(*it_con)->SetRefFromPort(NULL);
    }

    // If the connection end point was attached to the block's port.
    if((*it_con)->GetRefToPort() == port)
    {
        // Set the ref to port to NULL
        (*it_con)->SetRefToPort(NULL);
    }
}
}
```

All the system model's connections are iterated over, and if the reference-from-port or reference-to-port (port reference) matches that passed in ("port"), i.e. the one from which the connection end point should be disconnected, then the reference-from-port or reference-to-port is set to NULL. This disconnects the connection head or tail points, i.e., end points, from the port of the block that is to be deleted.

## 8.8 SUMMARY

Branch points are bend points on a primary connection object that may have other secondary connection tail points attached to them. To attach a connection tail point to a bend point, various modifications and additions were made to the project, including the introduction of the functions: GetRefFromPoint(), SetRefFromPoint(), of the CConnection class and CDiagramEngDoc::SnapConnectionTailPointToBendPoint(). The UpdateConnectionPointTailToBendPoint() function was required to keep the connection emanating from a bend point, attached to the moving bend point. The deletion of a bend point to which a secondary connection is attached required a disconnecting of the tail point first, using the CDiagramEngDoc::DisconnectTailPointFromBendPoint() function. The deletion of a whole primary connection line containing bend points to which another secondary connection's tail point is attached required a similar CDiagramEngDoc function named DisconnectTailPointsFromBendPoints() to perform a disconnection prior to deletion. A problem concerning the insertion of bend points was resolved using the CDiagramEngDoc::OnInsertBendPoint() and CheckPointOnLineSegment() functions. The automatic connection of connection end points to ports and bend points, allowing the direct connection of block ports, was performed by the CDiagramEngDoc::SnapConnectionEndPointsAfterInitialConstruction() function. Finally, the deletion of a block requires any connection that may be attached to its ports to first be disconnected. This was performed using the CDiagramEngDoc functions DisconnectEndPointsFromPorts(), to iterate through the vector of input and output ports, and DisconnectEndPointFromPort(), to perform the disconnection from the actual port.

## 9 Block Dialog Windows

### 9.1 INTRODUCTION

Blocks may be placed on the palette, and connections may be drawn to connect the blocks together. However, before a simulation can be initiated, block parameters need to be set using a dialog window, and the values of these variables need to be updated to the underlying code. Double-left-clicking on any of the blocks should invoke the block dialog window for that particular block and clicking the OK button should update the entered data to the program variables. The following step-by-step instructions indicate how functionality can be added to the code to allow block parameter values to be assigned to a block via a dialog window invoked upon double-left-clicking a block.

### 9.2 PROCESSING A LEFT-BUTTON-DOUBLE-CLICK EVENT

The left-button-double-click event is used to invoke the block-related dialog window to be used to enter data for a model block. Add functionality for this event by invoking the MFC ClassWizard, choose CDiagramEngView as the class name, select the WM_LBUTTONDBLCLK message, add the event-handler function, OnLButtonDblClk(), to the CDiagramEngView class, and edit it as follows.

```
void CDiagramEngView::OnLButtonDblClk(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)
    int dbl_click_flag = 0;
    // Assume that a block is being double-clicked: if so
    dbl_click_flag = 1, if not, dbl_click_flag = 0.
    dbl_click_flag = GetDocument()->DoubleLeftClickBlock(point);
    // DiagramEng (end)
    CView::OnLButtonDblClk(nFlags, point);
}
```

The developer will notice the call to the CDiagramEngDoc-based method, DoubleLeftClickBlock(), to process the document-based double-left-click action. Hence, add a member function to the CDiagramEngDoc class with prototype, int CDiagramEngDoc::DoubleLeftClickBlock(CPoint point), and edit the function as shown in the following code. At this stage upon double-left-clicking a block, a simple message appears indicating that a block has been successfully double-clicked.

```
int CDiagramEngDoc::DoubleLeftClickBlock(CPoint point)
{
    int dbl_click_flag = 0; // if block double-clicked flag = 1, else
    flag = 0.
    double blk_width; // block width
    double dist; // dist bw mouse click and CM of block.
    CPoint blk_posn; // block posn.
    list<CBlock*>::iterator it_blk;
// Get a copy of the blk_list in the system model
list<CBlock*> &blk_list = GetSystemModel().GetBlockList();
// MUST BE A REFERENCE!
// Iterate through block list
for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
{
    blk_posn = (*it_blk)->GetBlockPosition();
    blk_width = (*it_blk)->GetBlockShape().GetBlockWidth();
    dist = sqrt(pow(blk_posn.x - point.x,2) +
    pow(blk_posn.y - point.y,2));
    // If the block is clicked
    dbl_click_flag = 0; // reset to zero
    if(dist <= 0.8*blk_width*0.5)
    {
        // Print a msg. that block double-clicked
        AfxMessageBox("\nCdiagramEngDoc::DoubleLeftClickBlock() \n",
        MB_OK, 0);
        // Invoke the block-related dialog wnd para setting fn
        //(*it_blk)->blockDlgWndParameterInput();
        // Since this block has been double-clicked, then break
        dbl_click_flag = 1;
        break;
    }
} // end for
return dbl_click_flag;
}
```

The developer will notice that the call “(*it_blk)->BlockDlgWndParameterInput()” has been commented out at this stage as the block-based dialog window parameter input function has not yet been added to the project. This line may be uncommented after the function is added for the classes concerned and the proper block dialog window will be presented upon double-left-clicking a block on the palette.

### 9.3 ADDING DIALOG WINDOWS TO ACCEPT USER INPUT

A dialog window allows the user to interactively set various block parameters by selecting dialog controls, e.g., check boxes and radio buttons, and entering input data, using, e.g., edit boxes, that are then updated to the program variables. The dialog window presents default values initially and then upon subsequent block double-click events the current state of the program variables is shown. Two classes are used for each block: the derived CBlock class itself, which represents the block’s parameters, and the derived CDialog class, which is used to display the block’s parameters to the user in a dialog window. For example, the Constant block is modeled using a CConstantBlock class derived from CBlock, and the dialog mechanism is provided through a CConstantBlockDlg class, derived from CDialog. The general procedure for adding dialog windows for the derived CBlock classes is separated into six logical steps:

- 1. Insert a new dialog window and add necessary controls.
- 2. Attach a class to the dialog window.
- 3. Attach variables to the dialog window controls.
- 4. Add functionality to the dialog window buttons.
- 5. Add functionality to initialize variables.
- 6. Add the overriding BlockDlgWndParameterInput() function to the derived block class.
