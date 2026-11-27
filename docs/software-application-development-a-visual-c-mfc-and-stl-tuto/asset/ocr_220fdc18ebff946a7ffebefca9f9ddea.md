```
// -- ERASE INPUT PORTS FROM VEC THAT DO NOT HAVE CONNECTIONS
ATTACHED
it_port = vec_input_ports.begin();
while(it_port != vec_input_ports.end())
{
    // Reset connectivity flag to "not connected"
    connected = 0;

    // Iterate through connection list
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // If a connection is attached to this port
        if((*it_con)->GetRefToPort() == *it_port)
        {
            (*it_port)->SetPortArrowDirection(e_right_arrow);
            connected = 1;
        }
    }

    // If there are no connections to this port
    if(connected == 0)
    {
        // Delete the port
        delete *it_port; // delete port pointed to by it_port
        it_port = vec_input_ports.erase(it_port); // delete element
        at offset it_port and return the loc of the next item
    }
    else
    {
        it_port++;
    }
}// end while it_port

// -- GET THE NO. OF ADD AND SUBTRACT PORTS (with connections
attached) REMAINING IN THE DEPLETED LIST
for(it_port = vec_input_ports.begin(); it_port != vec_input_ports.
end(); it_port++)
{
    if((*it_port)->GetPortName() == "+")
    {
        cnt_adds++;
    }
    if((*it_port)->GetPortName() == "-")
    {
        cnt_subtracts++;
    }
}

// Simple msg.
sMsg.Format("\n CSumBlock::ResetInputPorts(), n_add_ports = %d,
cnt_adds = %d, n_subtract_ports = %d, cnt_subtracts = %d\n",
n_add_ports, cnt_adds, n_subtract_ports, cnt_subtracts);
//AfxMessageBox(sMsg, nType, nDHelp);

// -- ADD OR DELETE THE DIFFERENCE IN THE NO. OF ADD PORTS
if(n_add_ports > cnt_adds)
{
    for(i=0; i<(n_add_ports - cnt_adds); i++)
```