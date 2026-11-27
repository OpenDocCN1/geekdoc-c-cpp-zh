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
    vector<CPort*> &vec_of_output_ports = block->
        >GetVectorOfOutputPorts();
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
```