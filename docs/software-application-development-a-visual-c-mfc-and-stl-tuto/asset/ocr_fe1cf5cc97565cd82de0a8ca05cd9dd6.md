![](bbox=[0.11, 0.08, 0.49, 0.22])

![](bbox=[0.51, 0.08, 0.89, 0.22])

![](bbox=[0.11, 0.24, 0.49, 0.38])

![](bbox=[0.51, 0.24, 0.89, 0.38])

FIGURE 15.4 The Divide and Sum blocks: (a) their default number of ports with connections attached, (b) an increase in the number of ports preserving the connections, (c) an increase in the number of ports not preserving the connection order (zero multiplication ports and four division ports for the Divide block and four input ports for the Sum block), and (d) automatic detachment of all input port connections when switching completely from one port sign type to another.

Now upon running the program, a user-defined number of ports may be added to the Divide and Sum blocks, and connections may be attached to their ports, as shown in Figure 15.4. If more ports are desired, in addition to an existing connection, then they are added; if fewer ports are required, then ports are deleted and connections detached automatically.

The immediately recognizable problem with the current method of inputting multiplication, division, addition, and subtraction ports is that the user does not know the sign associated with the port and has limited control over where the ports should be located. Furthermore, there is an automatic reordering of the ports on the left face of the Divide block or on the left semicircle of the Sum block that places them from the top down, ordered in a sequential manner with multiplication ports preceding division ports (Divide block), and addition ports preceding subtraction ports (Sum block). These problems will be addressed later through the use of a Set Properties entry on the Context menu, which will allow the user to define the sign type and the port position angle, \(\theta\).

# 15.4 DRAWING PORTS DEPENDING ON CONNECTION STATUS

Presently, port icons represent block ports both when connections are attached and unattached: functionality is added here to only draw port icons when the connection object is unattached, but upon connection, the port icon disappears, signifying that the connection end point (head or tail) is properly connected. Later a port sign graphic will be added, indicating whether a multiplication, “x”, division, “/”, addition, “+”, or subtraction, “-”, input port was added.

The CBlock::DrawBlockPorts() function should be edited with a call to check whether a connection object is attached to a port; if so, then the port should not be drawn. Hence, edit