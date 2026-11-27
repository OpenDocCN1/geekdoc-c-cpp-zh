```
void CBlock::SetBlockPosition(CPoint blk_posn)
{
    vector<CPort*>::iterator it_port;      // vector iterator.

    // Set the member var. to the incoming value.
    m_ptBlockPosition = blk_posn;

    // Calculate the position of the ports associated with this block
    // since its position has moved by iterating through the vector
    // of i/o ports.

    // Iterate through vec of input ports
    for(it_port = m_vecInputPorts.begin(); it_port != m_vecInputPorts.end();
        it_port++)
    {
        // Calculate the new port position
        (*it_port)->CalculatePortPosition();   // deref the iterator
        // to get the ptr-to-CPort obj.

        // Update any connection head end point associated with the port.
        m_pParentSystemModel->UpdateConnectionPointHead(*it_port);
        // deref the iterator to get the ptr-to-CPort obj.
    }

    // Iterate through vec of output ports
    for(it_port = m_vecOutputPorts.begin(); it_port != m_vecOutputPorts.end();
        it_port++)
    {
        // Calculate the new port position
        (*it_port)->CalculatePortPosition();   // deref the iterator
        // to get the ptr-to-CPort obj.

        // Update any connection tail end point associated with the port.
        m_pParentSystemModel->UpdateConnectionPointTail(*it_port);
        // deref the iterator to get the ptr-to-CPort obj.
    }
}
```

The developer will notice that the update functions are called on the pointer-to-parent-system-model, “m_pParentsSystemModel”: a member variable of the CBlock class. If this pointer member variable were not present, then the system model object, “m_SystemModel”, would have to be retrieved explicitly by first calling GetDocumentGlobalFn(), followed by GetSystemModel(), which would require the inclusion of the “DiagramEngDoc.h” header file at the top of the “Block.cpp” source file. The power of the pointer, “m_pParentSystemModel”, is particularly important here: a block can “know” the model to which it belongs quite easily.

Finally, to update the head and tail points to the ports to which they are snap-associated, two new functions need to be added to the CSystemModel class that iterate through the connection list, “m_lstConnection”, retrieve the port-reference variable, i.e., the port address, and compare this to the pointer-to-CPort argument, “port”, passed into the function.

Add a public member function to the CSystemModel class, with the prototype, void CSystemModel::UpdateConnectionPointHead(CPort *port), and edit it as shown.

```
void CSystemModel::UpdateConnectionPointHead(CPort *port)
{
    list<CConnection*>::iterator it_con;

    // Iterate through the list of connections to check for connection
    // end pt. updating due to port associations
```