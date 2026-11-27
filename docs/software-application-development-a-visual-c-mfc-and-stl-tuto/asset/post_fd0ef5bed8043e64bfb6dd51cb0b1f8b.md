
the DrawBlockPorts() function with the conditional clause, “if(CheckPortConnection (*it_port) == 0)”, prior to the call to DrawPort() for both the vector of input and output ports, as shown in bold in the following.

```cpp
void CBlock::DrawBlockPorts(CDC *pDC)
{
    vector<CPort*>::iterator it_port; // vector iterator.
    //AfxMessageBox("\n CBlock::DrawBlockPorts()\n", MB_OK, 0);
    // Iterate through vec of input ports
    for(it_port = m_vecInputPorts.begin(); it_port != m_vecInputPorts.end(); it_port++)
    {
        // Draw port if not connected to a connection object
        if(CheckPortConnection(*it_port) == 0)
        {
            (*it_port)->DrawPort(pDC); // call CPort::DrawPort()
        }
    }
    // Iterate through vec of output ports
    for(it_port = m_vecOutputPorts.begin(); it_port != m_vecOutputPorts.end(); it_port++)
    {
        // Draw port if not connected to a connection object
        if(CheckPortConnection(*it_port) == 0)
        {
            (*it_port)->DrawPort(pDC); // call CPort::DrawPort()
        }
    }
}
```

Now add a public member function to the CBlock class taking a pointer-to-CPort argument, i.e., the address of the port, and returning an integer, identifying port connectivity: int CBlock::CheckPortConnection(CPort *port). Edit the function as shown in the following, checking the reference-to, “m_pRefToPort”, for an input port and the reference-from-port, “m_pRefFromPort”, for an output port.

```cpp
int CBlock::CheckPortConnection(CPort *port)
{
    // Input: ptr-to-CPort, i.e. the address of the port.
    list<CConnection*>::iterator it_con; // iterator for list of CConnection ptrs.
    // Get the connection list
    list<CConnection*> &con_list = GetParentSystemModel()->GetConnectionList();
    // Iterate through the list of connections and check connectivity.
    for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
    {
        // Check whether a connection object is attached to the input
        // port.
        if((*it_con)->GetRefToPort() == port)
        {
            return 1;
        }
        // Check whether a connection object is attached to the output
        // port.
        if ((*it_con)->GetRefFromPort() == port)
        {
            return 1;
        }
    }
    return 0;
}
```

![](img/6111abe16905abce988c6281cdf49178_404_0.png)

FIGURE 15.5 Port icons indicating connectivity of connection objects: (a) icons present, indicating no connections in the connected state, and (b) icons absent, indicating proper connection to ports.

Figure 15.5 indicates block input and output port icons prior to connection and their absence as a result of proper connection.

## 15.5 DRAWING PORT SIGNS

One of the problems with adding multiplication and division or addition and subtraction ports to the Divide and Sum blocks, respectively, is that the signs of the ports are not displayed. To make this port-based information clearer, a DrawPortSign() function call should be made from within the CBlock::DrawBlockPorts() method as shown in bold in the following.

```cpp
void CBlock::DrawBlockPorts(CDC *pDC)
{
    vector<CPort*>::iterator it_port; // vector iterator.

    //AfxMessageBox("\n CBlock::DrawBlockPorts()\n", MB_OK, 0);

    // Iterate through vec of input ports
    for(it_port = m_vecInputPorts.begin(); it_port != m_vecInputPorts.end(); it_port++)
    {
        // Draw port if not connected to a connection object
        if(CheckPortConnection(*it_port) == 0)
        {
            (*it_port)->DrawPort(pDC); // call CPort::DrawPort()
        }

        // Draw port signs
        (*it_port)->DrawPortSign(pDC);
    }

    // Iterate through vec of output ports
    for(it_port = m_vecOutputPorts.begin(); it_port != m_vecOutputPorts.end(); it_port++)
    {
        // Draw port if not connected to a connection object
        if(CheckPortConnection(*it_port) == 0)
        {
            (*it_port)->DrawPort(pDC); // call CPort::DrawPort()
        }

        // Draw port signs
        (*it_port)->DrawPortSign(pDC);
    }
}
```

Both the vector of input and output ports are iterated over, and DrawPortSign() is called upon the pointer-to-CPort object by dereferencing the "it_port" iterator. Now, add a public member function to the CPort class with the prototype void CPort::DrawPortSign(CDC *pDC) and edit the function as follows.

```cpp
void CPort::DrawPortSign(CDC *pDC)
{
    int bounding_rect = 0; // bounding rectangle around the port sign
    int pen_color; // local pen color
    int pen_width; // local pen width
    double blk_width; // block width
    double sign_width; // sign square ('block') width
    double scale = 0.85; // scaling constant
    CPoint blk_pos; // position of the block upon which the port and port sign reside
    CPoint pt(4); // pt array holding pts to draw sign graphic
    CPoint sign_posn; // position of the center of the box within which the sign is placed
    CString port_name; // name of port, i.e. the sign to be placed next to the port
    // Get block and sign properties
    blk_width = m_RefToBlock.GetBlockShape().GetBlockWidth();
    sign_width = 0.1*blk_width;
    // -- GET SIGN POSITION, i.e. center of square that holds the sign icon
    sign_posn = CalculatePortSignPosition(scale);
    // -- PREPARE PEN FOR DRAWING THE SIGN GRAPHIC
    pen_color = RGB(0,0,0); // White = RGB(255,255,255), Black = RGB(0,0,0)
    pen_width = 1;
    // Create the pen
    CPen lpen(PS_SOLID, pen_width, pen_color);
    // Select the pen as the drawing obj.
    // The value returned by SelectObject() is a ptr to the obj. being replaced, i.e. an old-pen-ptr.
    CPen *pOldPen = pDC->SelectObject(&lpen);
    // -- SET SIGN COORDS BASED UPON PORT NAME, I.E. PORT SIGN: '*', '/', '+', '-', or '_'
    port_name = GetPortName();
    if(port_name == "_") // underscore not minus
    {
        // No sign to be drawn
        bounding_rect = 0;
    }
    else if(port_name == "*")
    {
        // Set coords of multiplication sign 'x'
        pt[0].x = sign_posn.x - 0.3*sign_width;
        pt[0].y = sign_posn.y - 0.3*sign_width;
        pt[1].x = sign_posn.x + 0.3*sign_width;
        pt[1].y = sign_posn.y + 0.3*sign_width;
        pt[2].x = pt[0].x;
        pt[2].y = pt[1].y;
        pt[3].x = pt[1].x;
        pt[3].y = pt[0].y;

        // Draw the sign
        pDC->MoveTo(pt[0]);
        pDC->LineTo(pt[1]);
        pDC->MoveTo(pt[2]);
        pDC->LineTo(pt[3]);

        // Redraw in reverse direction to make sign perfect.
        pDC->MoveTo(pt[1]);
        pDC->LineTo(pt[0]);
        pDC->MoveTo(pt[3]);
        pDC->LineTo(pt[2]);

        bounding_rect = 0;
    }
    else if(port_name == "/")
    {
        // Set coords of divide sign '/'
        pt[0].x = sign_posn.x - 0.3*sign_width;
        pt[0].y = sign_posn.y + 0.3*sign_width;
        pt[1].x = sign_posn.x + 0.3*sign_width;
        pt[1].y = sign_posn.y - 0.3*sign_width;

        // Draw the sign
        pDC->MoveTo(pt[0]);
        pDC->LineTo(pt[1]);

        // Redraw in reverse direction.
        pDC->MoveTo(pt[1]);
        pDC->LineTo(pt[0]);

        bounding_rect = 0;
    }
    else if(port_name == "+")
    {
        // Set coords of plus sign '+'
        pt[0].x = sign_posn.x;
        pt[0].y = sign_posn.y - 0.3*sign_width;
        pt[1].x = sign_posn.x;
        pt[1].y = sign_posn.y + 0.3*sign_width;
        pt[2].x = sign_posn.x - 0.3*sign_width;
        pt[2].y = sign_posn.y;
        pt[3].x = sign_posn.x + 0.3*sign_width;
        pt[3].y = sign_posn.y;
        // Draw the sign
        pDC->MoveTo(pt[0]);
        pDC->LineTo(pt[1]);
        pDC->MoveTo(pt[2]);
        pDC->LineTo(pt[3]);
        // Redraw in reverse direction
        pDC->MoveTo(pt[1]);
        pDC->LineTo(pt[0]);
        pDC->MoveTo(pt[3]);
        pDC->LineTo(pt[2]);
        bounding_rect = 0;
    }
    else if(port_name == "-")
    {
        // Set coords of minus sign '-'
        pt[0].x = sign_posn.x - 0.3*sign_width;
        pt[0].y = sign_posn.y;
        pt[1].x = sign_posn.x + 0.3*sign_width;
        pt[1].y = sign_posn.y;
        // Draw the sign
        pDC->MoveTo(pt[0]);
        pDC->LineTo(pt[1]);
        // Redraw in reverse direction
        pDC->MoveTo(pt[1]);
        pDC->LineTo(pt[0]);
        bounding_rect = 0;
    }
    // Draw a bounding rectangle
    if (bounding_rect)
    {
        // Set rectangle points
        pt[0].x = sign_posn.x - 0.3*sign_width;
        pt[0].y = sign_posn.y - 0.3*sign_width;
        pt[1].x = sign_posn.x + 0.3*sign_width;
        pt[1].y = sign_posn.y + 0.3*sign_width;
        pt[2].x = pt[0].x;
        pt[2].y = pt[1].y;
        pt[3].x = pt[1].x;
        pt[3].y = pt[0].y;
        // Draw bounding rectangle
        pDC->MoveTo(pt[0]);
        pDC->LineTo(pt[2]);
        pDC->LineTo(pt[1]);
        pDC->LineTo(pt[3]);
        pDC->LineTo(pt[0]);
    }
    // Reset the prev. pen
    pDC->SelectObject(pOldPen);
}
```
