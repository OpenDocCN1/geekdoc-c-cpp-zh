```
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

```
CPort* CDiagramEngDoc::SnapConnectionHeadPointToPort(CPoint &head_pt)
{
    // Passing in a point by reference, and returning a prt-to-CPort
    "m_pRefToPort".

    int port_connected = 0;
    double disc_r = 0.1*m_dDeltaLength;
    double dist_to_port;
    CPoint port_posn;
    CString sMsg; // main mag string
    CString sMsgTemp; // temp mag string
    UINT nType = MB_OK; // style of mag. box
    UINT nIDhelp = 0; // help context ID for the msg
    list<CBlock*>::iterator it_blk;
    list<CBlock*> blk_list = GetSystemModel()->GetBlockList();
    vector<CPort*> vec_input_ports;
    vector<CPort*>::iterator it_port;

    // Iterate through block list
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        vec_input_ports = (*it_blk)->GetVectorOfInputPorts();
```