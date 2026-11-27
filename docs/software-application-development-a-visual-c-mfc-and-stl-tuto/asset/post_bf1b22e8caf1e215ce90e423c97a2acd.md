
The DrawPortSign() function draws the correct sign type, "X", "Y", "+", or "-", based on the CString member variable, "m_strPortName", denoting the name, or more specifically the identifier, of the input ports. "X", "Y", "+" or "-", and output port, "-" Initially the block and sign parameters are set, then a call to CalculatePortSignPosition() is made to determine the correct position of the port sign. This function is very similar to CalculatePortPosition(), introduced in Chapter 4, but uses a scaling factor to place the sign associated with the port on the interior of the block toward the block center. The following changes should be made to implement the CalculatePortSignPosition() function:

- Add a private CPoint member variable to the CPort class named "m_ptPortSignPosition".
- Add a public member method to the CPort class with the prototype CPoint CPort::CalculatePortSignPosition(double scale).
- Add a public member function to the CPort class to set the port sign position, with prototype void CPort::SetPortSignPosition(CPoint sign_posn).
- Add a public constant member function to the CPort class to get the port sign position, with prototype CPoint CPort::GetPortSignPosition(void) const.

Edit these functions as shown in the following.

```
CPoint CPort::CalculatePortSignPosition(double scale)
{
    int count; // no. of times 360 divides into m_dPortPositionAngle
    double c; // length of ray from triangle CM to port posn on bndy of triangle.
    double d; // opp. side length of a subtriangle with hypotenuse h, and adjacent side length width/2.
    double eps = 0.0087; // epsilon value (radians) to allow setting of angle at 2*pi; (0.0087 radians = 0.5 degrees)
    double h; // hypotenuse of a subtriangle with opp. side length d, and adjacent side length width/2.
    double height = m_pRefToBlock->GetBlockShape().GetBlockHeight();
    double pi = PI;
    double r; // length of port sign posn vector.
    double theta; // m_dPortPositionAngle converted to an angle in radians.
    double theta_crit; // critical theta value used to determine sign_posn.x and sign_posn.y
    double width = m_pRefToBlock->GetBlockShape().GetBlockWidth();
    CPoint blk_posn = m_pRefToBlock->GetBlockPosition();
    CPoint sign_posn;
    CPoint blockDirection = m_pRefToBlock->GetBlockShape().GetBlockDirection();
    CBlockShape e_blk_shape = m_pRefToBlock->GetBlockShape().GetBlockShapeType();
    CString sMsg;
    UINT nType = MB_OK; // style of msg. box
    UINT nIDHelp = 0; // help context ID for the msg.
    // Scale the width and height
    height = scale*height;
    width = scale*width;
    // Convert port position angle into domain [0,360]
    if(m_dPortPositionAngle > 360.00)
    {
        count = int(m_dPortPositionAngle/360.00);
        m_dPortPositionAngle = m_dPortPositionAngle - count*360.00;
    }
    if(m_dPortPositionAngle < 0.00)
    {
        count = int(fabs(m_dPortPositionAngle/360.00));
        m_dPortPositionAngle = m_dPortPositionAngle + (count + 1)*360.00;
    }
    // Convert port position angle from degrees into radians
    theta = m_dPortPositionAngle*pi/180.00;
    //sMsg.Format("\n CPort::CalculatePortSignPosition(), m_dPortPositionAngle = %f, theta = %f, 2*pi+eps = %f\n", m_dPortPositionAngle, theta, 2*pi+eps);
    //AfxMessageBox(sMsg, nType, nIDHelp);
    // Switch upon shape
    switch(e_blk_shape)
    {
    case e_ellipse:
        sign_posn.x = blk_posn.x + 0.5*width*cos(theta);
        sign_posn.y = blk_posn.y - 0.5*width*sin(theta);
        break;
    case e_rectangle: // rectangle caters for squares (width = height) and rectangles (width != height)
        theta_crit = atan(height/width); // atan2(y,x) = arctangent of y/x
        if((theta >= 0) && (theta <= theta_crit))
        {
            r = width/(2*cos(theta));
            sign_posn.x = blk_posn.x + width*0.5;
            //sign_posn.y = blk_posn.y - r*sin(theta);
            sign_posn.y = m_ptPortPosition.y;
        }
        if((theta > theta_crit) && (theta < (pi - theta_crit)))
        {
            r = height/(2*sin(theta));
            //sign_posn.x = blk_posn.x + r*cos(theta);
            sign_posn.x = m_ptPortPosition.x;
            sign_posn.y = blk_posn.y - height*0.5;
        }
        if((theta >= (pi - theta_crit)) && (theta <= (pi + theta_crit)))
        {
            r = -width/(2*cos(theta));
            sign_posn.x = blk_posn.x - width*0.5;
            //sign_posn.x = blk_posn.y - r*sin(theta);
            sign_posn.y = m_ptPortPosition.y;
        }
        if((theta > (pi + theta_crit)) && (theta < (2*pi - theta_crit)))
        {
            r = -height/(2*sin(theta));
            //sign_posn.x = blk_posn.x + r*cos(theta);
            sign_posn.x = m_ptPortPosition.x;
            sign_posn.y = blk_posn.y + height*0.5;
        }
        if ((theta >= (2*pi - theta_crit)) && (theta <= (2*pi + eps)))
        {
            r = width/(2*cos(theta));
            sign_posn.x = blk_posn.x + width*0.5;
            //sign_posn.y = blk_posn.y - r*sin(theta);
            sign_posn.y = m_ptPortPosition.y;
        }
        break;
    case e_triangle:
        // Get lengths of subtriangle sides: hypotenuse h, opp. side length d, and base side length width/2.
        d = (width/2)*tan(pi/6);
        h = width/sqrt(3);
        if(e_blk_direction == e_right) // triangle pointing to the right.
        {
            if ((theta >= 0) && (theta < 2*pi/3))
            {
                c = h/(2*sin(5*pi/6 - theta)); // length of ray from CM to port sign posn near bndy of triangle.
                sign_posn.x = blk_posn.x + c*cos(theta);
                sign_posn.y = blk_posn.y - c*sin(theta);
            }
            if ((theta >= 2*pi/3) && (theta <= 4*pi/3))
            {
                sign_posn.x = blk_posn.x - d;
                //sign_posn.y = blk_posn.y - d*tan(pi - theta);
                sign_posn.y = m_ptPortPosition.y;
            }
            if ((theta > 4*pi/3) && (theta <= (2*pi + eps)))
            {
                c = h/(2*sin(theta - 7*pi/6));
                sign_posn.x = blk_posn.x + c*cos(theta);
                sign_posn.y = blk_posn.y - c*sin(theta);
            }
        }
        else if(e_blk_direction == e_left) // triangle pointing to the left.
        {
            if ((theta >= 0) && (theta <= pi/3))
            {
                sign_posn.x = blk_posn.x + d;
                //sign_posn.y = blk_posn.y - d*tan(theta);
                sign_posn.y = m_ptPortPosition.y;
            }
            if ((theta > pi/3) && (theta <= pi))
            {
                c = h/(2*sin(theta - pi/6)); // length of ray from CM to port sign posn near bndy of triangle.
                sign_posn.x = blk_posn.x + c*cos(theta);
                sign_posn.y = blk_posn.y - c*sin(theta);
            }
            if ((theta > pi) && (theta < 5*pi/3))
            {
                c = h/(2*sin(11*pi/6 - theta));
                sign_posn.x = blk_posn.x + c*cos(theta);
                sign_posn.y = blk_posn.y - c*sin(theta);
            }
            if ((theta >= 5*pi/3) && (theta <= (2*pi + eps)))
            {
                sign_posn.x = blk_posn.x + d;
                //sign_posn.y = blk_posn.y + d*tan(2*pi - theta);
                sign_posn.y = m_ptPortPosition.y;
            }
        }
        else
        {
            // Print msg.
            //sMsg.Format("\n CPort::CalculatePortSignPosition()\n blk_direction for triangles should be e_left or e_right only!");
            //AfxMessageBox(sMsg, nType, nIDHelp);
        }
        break;
    default:
        // no code for now
        break;
    } // end switch

    // Set port sign position within CalculatePortSignPosition() to prevent an additional call.
    SetPortSignPosition(sign_posn);

    return sign_posn;
}
```

```
void CPort::SetPortSignPosition(CPoint sign_posn)
{
    m_ptPortSignPosition = sign_posn;
}
```

```
CPoint CPort::GetPortSignPosition() const
{
    return m_ptPortSignPosition;
}
```

The combination of the DrawPortSign() and CalculatePortSignPosition() functions allows the port signs to be drawn by first setting the points of a CPoint array, and then using MoveTo() and LineTo() passing the CPoint object as an argument. A bounding rectangle may also be drawn around the sign if desired. A redrawing of the line segments used in the sign graphic was done in both directions (as seen in the code) to obtain a completely symmetrical appearance. This should not need to be performed but did resolve the unsymmetrical appearance problem that occurred when only drawing lines in one direction.

Figure 15.6 shows the Divide and Sum blocks with port and port sign graphics: when a connection object is connected to a port, the port graphic disappears as desired, leaving the port sign visible and indicating the type of mathematical operation to be conducted at the input port.
