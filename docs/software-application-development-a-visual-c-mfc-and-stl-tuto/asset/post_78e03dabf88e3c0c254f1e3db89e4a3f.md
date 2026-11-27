
```cpp
list<CBlock*> blk_list = GetSystemModel()->GetBlockList();
vector<CPort*> vec_input_ports;
vector<CPort*>::iterator it_port;

// Iterate through block list
for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
{
    vec_input_ports = (*it_blk)->GetVectorOfInputPorts();
    for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.end(); it_port++)
    {
        port_posn = (*it_port)->GetPortPosition();
        dist_to_port = sqrt(pow(head_pt.x - port_posn.x,2) +
        pow(head_pt.y - port_posn.y,2));

        if(dist_to_port < disk_r)
        {
            head_pt = port_posn;
            return (*it_port); // return CPort*, i.e. a_to_port
        }
    }
}

// Return 0 if no "m_pRefToPort" returned earlier
return 0;
}
```

The changes that need to be made here to the SnapConnectionHeadPointToPort() function involve checking whether the port to which the head point is intended to be attached is already connected to another connection object; if so, then an error message should inform the user that it is not possible to make the connection, and if not, then the original mechanism of updating the head point position and returning the address of the port should take effect. The modified version of the function with new code inserted in bold is shown in the following.

```cpp
CPort* CDiagramEngDoc::SnapConnectionHeadPointToPort(CPoint &head_pt)
{
    // Passing in a point by reference, and returning a ptr-to-CPort
    "m_pRefToPort".

    int port_connected = 0;
    double disc_r = 0.1*m_dDeltaLength;
    double dist_to_port;
    CPoint port_posn;
    CString sMsg; // main msg string
    CString sMsgTemp; // temp msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg
    list<CBlock*>::iterator it_blk;
    list<CBlock*> blk_list = GetSystemModel()->GetBlockList();
    vector<CPort*> vec_input_ports;
    vector<CPort*>::iterator it_port;

    // Iterate through block list
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        vec_input_ports = (*it_blk)->GetVectorOfInputPorts();
        for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.end(); it_port++)
        {
            port_posn = (*it_port)->GetPortPosition();
            dist_to_port = sqrt(pow(head_pt.x - port_posn.x,2) +
                pow(head_pt.y - port_posn.y,2));
            if(dist_to_port < disc_r)
            {
                // Check whether port is connected: (0) disconnected, (1) connected
                port_connected = (*it_blk)->CheckPortConnection(*it_port);
                if(port_connected == 0) // if no connection to this port
                {
                    head_pt = port_posn;
                    return (*it_port); // return CPort*, i.e. a to_port
                }
                else if(port_connected == 1)
                {
                    // Error Msg.
                    sMsgTemp.Format("\n WARNING! Connection Failure.\n");
                    sMsg += sMsgTemp;
                    sMsgTemp.Format("\n Existing connection attached to\nthis port.");
                    sMsg += sMsgTemp;
                    sMsgTemp.Format("\n Please attach connection to an\nalternative port. \n");
                    sMsg += sMsgTemp;
                    AfxMessageBox(sMsg, nType, nIDHelp);
                }
            }
        }
    }
    // Return 0 if no "m_pRefToPort" returned earlier
    return 0;
}
```

Now upon running the code, the user may attach a connection to a port and attempt to connect another connection to the same port; as a result, an error message will be displayed indicating that an alternative port should be chosen (see Figure 18.4).

## 18.4.2 AUGMENT THE SnapConnectionTailPointToPort() FUNCTION

The changes that need to be made to the SnapConnectionTailPointToPort() function are very similar to those made to the SnapConnectionHeadPointToPort() function earlier. That is, if there already exists a tail point connected to an output port, then another tail point is not allowed to be connected to the same port. The original and modified versions of the former function are provided as follows, with the new code inserted shown in bold.

```cpp
CPort* CDiagramEngDoc::SnapConnectionTailPointToPort(CPoint &tail_pt)
{
// Passing in a point by reference, and returning a ptr-to-CPort
"m_pRefFromPort".
double disc_r = 0.1*m_dDeltaLength;
double dist_to_port;
CPoint port_pos;
list<CBlock*>::iterator it_blk;
list<CBlock*> blk_list = GetSystemModel()->GetBlockList();
vector<CPort*> vec_output_ports;
vector<CPort*>::iterator it_port;

// Iterate through block list
for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
{
    vec_output_ports = (*it_blk)->GetVectorOfOutputPorts();
    for(it_port = vec_output_ports.begin(); it_port != vec_output_ports.end(); it_port++)
    {
        port_pos = (*it_port)->GetPortPosition();
        dist_to_port = sqrt(pow(tail_pt.x - port_pos.x,2) +
            pow(tail_pt.y - port_pos.y,2));
        if(dist_to_port < disc_r)
        {
            tail_pt = port_pos;
            return (*it_port); // return CPort*, i.e. a from_port
        }
    }
}

// Return 0 if no "m_pRefFromPort" returned earlier
return 0;
}
```

![](img/6111abe16905abce988c6281cdf49178_483_0.png)
![](img/6111abe16905abce988c6281cdf49178_483_1.png)
![](img/6111abe16905abce988c6281cdf49178_483_2.png)
![](img/6111abe16905abce988c6281cdf49178_483_3.png)

FIGURE 18.4 Preserving uniqueness of port-based connectivity: (a) a connection head point connected to a port, (b) an attempt to connect another head point to the same port, (c) the resulting error message, and (d) the selection of an alternative port.

```cpp
CPort* CDiagramEngDoc::SnapConnectionTailPointToPort(CPoint &tail_pt)
{
    // Passing in a point by reference, and returning a ptr-to-CPort
    "m_pRefFromPort".
    int port_connected;
    double disc_r = 0.1*m_dDeltaLength;
    double dist_to_port;
    CPoint port_pos;
    CString sMsg; // main msg string
    CString sMsgTemp; // temp msg string
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg
    list<CBlock*>::iterator it_blk;
    list<CBlock*> blk_list = GetSystemModel()->GetBlockList();
    vector<CPort*> vec_output_ports;
    vector<CPort*>::iterator it_port;
    // Iterate through block list
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        vec_output_ports = (*it_blk)->GetVectorOfOutputPorts();
        for(it_port = vec_output_ports.begin(); it_port != vec_output_ports.end(); it_port++)
        {
            port_pos = (*it_port)->GetPortPosition();
            dist_to_port = sqrt(pow(tail_pt.x - port_pos.x,2) +
                pow(tail_pt.y - port_pos.y,2));
            if(dist_to_port < disc_r)
            {
                // Check whether port is connected: (0) disconnected, (1) connected
                port_connected = (*it_blk)->CheckPortConnection(*it_port);
                if(port_connected == 0) // if no connection to this port
                {
                    tail_pt = port_pos;
                    return (*it_port); // return CPort*, i.e. a from_port
                }
                else if(port_connected == 1)
                {
                    // Error Msg.
                    sMsgTemp.Format("\n WARNING! Connection Failure.\n");
                    sMsg += sMsgTemp;
                    sMsgTemp.Format("\n Existing connection attached to\nthis port.");
                    sMsg += sMsgTemp;
                    sMsgTemp.Format("\n Please attach connection to an\nalternative port. \n");
                    sMsg += sMsgTemp;
                    AfxMessageBox(sMsg, nType, nIDHelp);
                }
            }
        }
    }
    // Return 0 if no "m_pRefFromPort" returned earlier
    return 0;
}
```

## 18.5 SUMMARY

The validating process is required before model computation in order to check that the model is correctly structured. A ValidateModel() function is used to call three entity-specific functions: (1) ValidateModelBlocks() checks that there exists at least one source and sink block in the model, (2) ValidateModelBlockPorts() checks the connection status of block ports and reports those that are disconnected, and (3) ValidateModelConnections() records all connections that are not fully connected to input and output ports or connection bend points. Changes are made to the program to draw model entities in the correct color, depending on the presence of model errors; the setting up of the pen's attributes is done higher in the call tree, in CSystemModel::DrawSystemModel(), rather than in the functions that are called from within this function, i.e., DrawConnection() and DrawArrowHead() of the CConnection class. Finally, the CDiagramEngDoc automatic connection functions, SnapConnectionHeadPointToPort() and SnapConnectionTailPointToPort() were modified with a call to CBlock::CheckPortConnection() to prevent the user from attaching more than one connection head or tail point to the same port.

## REFERENCE

- 1. Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.
