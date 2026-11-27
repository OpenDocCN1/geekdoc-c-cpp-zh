```
CSumBlock::CSumBlock(CPoint blk_posn, EBlockShape e_blk_shape) :
CBlock(blk_posn, e_blk_shape)
{
    SetBlockName("sum_block");

    // Create input and output ports
    CPort *p_input_port1 = new CPort(*this);
    CPort *p_input_port2 = new CPort(*this);
    CPort *p_output_port = new CPort(*this);

    // Set the port names
    p_input_port1->SetPortName("+");
    p_input_port2->SetPortName("+");
    p_output_port->SetPortName("-");

    // Set the port posns.
    p_input_port1->SetPortPositionAngle(180.0); // port on left side
    at 180.0
    p_input_port1->CalculatePortPosition();
    p_input_port2->SetPortPositionAngle(270.0); // port below at 270.0
    p_input_port2->CalculatePortPosition();
    p_output_port->SetPortPositionAngle(0.0); // port on right side
    at 0.0
    p_output_port->CalculatePortPosition();

    // Set the port arrow directions
    p_input_port1->SetPortArrowDirection(e_right_arrow);
    p_input_port2->SetPortArrowDirection(e_up_arrow);
    p_output_port->SetPortArrowDirection(e_right_arrow);

    // Add the port to the vector of ports
    GetVectorOfInputPorts().push_back(p_input_port1);
    GetVectorOfInputPorts().push_back(p_input_port2);
    GetVectorOfOutputPorts().push_back(p_output_port);
}
```

# 4.7 DRAWING PORTS

Now that input and output ports have been constructed and added to their block-based input and output port vectors, these may be drawn via a call to CBlock::DrawBlockPorts() (note the plural, “ports”) from within the particular derived-block-overriding DrawBlock() function. For example, CConstantBlock::DrawBlock() calls DrawBlockPorts() of the CBlock class, and inside CBlock::DrawBlockPorts() the vector of input and output ports may be obtained and iterated over, and CPort::DrawPort() (note the singular, “port”) may be called to draw the particular vector-based port. The general steps involved to draw block ports are as follows.

+   1. Call CBlock::DrawBlockPorts()
+   2. Add CBlock::DrawBlockPorts()
+   3. Add CPort::DrawPort()

# 4.7.1 Call CBlock::DrawBlockPorts()

The CBlock-derived block classes all have an overriding virtual DrawBlock() member method in which derived-block-specific drawing functionality is provided, as introduced in Chapter 3. Now that a block’s ports can be constructed, they can be drawn via a call to DrawBlockPorts(), from within the derived block’s DrawBlock() function.