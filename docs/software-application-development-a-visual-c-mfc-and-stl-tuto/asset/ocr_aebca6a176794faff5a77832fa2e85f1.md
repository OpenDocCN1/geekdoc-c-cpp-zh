```
{
    CPort *p_input_port = new CPort(this);
    p_input_port->SetPortName("+"); // "+" sign assoc. with
                                    // input port
    vec_input_ports.push_back(p_input_port); // add port to the
                                             // end of the vector
}
```

```
else if(n_add_ports < cnt_adds)
{
    // -- DISCONNECT CONNECTIONS AND DELETE ADD PORTS
    it_port = vec_input_ports.begin();
    while((delete_ports == 1) && (it_port != vec_input_ports.end()))
    {
        if((*it_port)->GetPortName() == "+")
        {
            // Disconnect the connection object from the port
            pDoc->DisconnectEndPointFromPort(*it_port);

            // Delete port
            delete *it_port; // delete actual port pointed to by
                             it_port
            it_port = vec_input_ports.erase(it_port); // delete
                                                      element at offset it_port in vec (that held the port)
            cnt_adds--;
        }
        else
        {
            it_port++;
        }

        if(n_add_ports == cnt_adds)
        {
            delete_ports = 0;
        }
    } // end while
}
```

```
// -- ADD OR DELETE THE DIFFERENCE IN THE NO. OF SUBTRACT PORTS
if(n_subtract_ports > cnt_subtracts)
{
    for(i=0; i<(n_subtract_ports - cnt_subtracts); i++)
    {
        CPort *p_input_port = new CPort(this);
        p_input_port->SetPortName("-"); // "-" sign assoc. with
                                        // subtract port
        vec_input_ports.push_back(p_input_port); // add port to the
                                                 // end of the vector
    }
}
else if(n_subtract_ports < cnt_subtracts)
{
    // -- DISCONNECT CONNECTIONS AND DELETE SUBTRACT PORTS
    delete_ports = 1;
    it_port = vec_input_ports.begin();
    while((delete_ports == 1) && (it_port != vec_input_ports.end()))
```