```
double theta_crit; // critical theta value used to determine
port_posn.x and port_posn.y
double width = m_RefToBlock.GetBlockShape().GetBlockWidth();
CPoint blk_posn = m_RefToBlock.GetBlockPosition();
CPoint port_posn;
EBlockDirection e_blk_direc = m_RefToBlock.GetBlockShape().
GetBlockDirection();
EBlockShape e_blk_shape = m_RefToBlock.GetBlockShape().
GetBlockShapeType();
CString sMsg; // main msg string
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.
// Convert port position angle into domain [0,360]
if (m_dPortPositionAngle > 360.00)
{
count = int(m_dPortPositionAngle/360.00);
m_dPortPositionAngle = m_dPortPositionAngle - count*360.00;
}
if (m_dPortPositionAngle < 0.00)
{
count = int(fabs(m_dPortPositionAngle/360.00));
m_dPortPositionAngle = m_dPortPositionAngle +
(count + 1)*360.00;
}
// Convert port position angle from degrees into radians
theta = m_dPortPositionAngle*pi/180.00;
//sMsg.Format("\n CPort::CalculatePortPosition(),
m_dPortPositionAngle = $lf, theta = $3.15lf, 2*pi+eps = $3.15lf\n",
m_dPortPositionAngle, theta, 2*pi+eps);
//AfxMessageBox(sMsg, nType, nIDhelp);
// Switch upon shape
switch(e_blk_shape)
case e_ellipse:
port_posn.x = blk_posn.x + 0.5*width*cos(theta);
port_posn.y = blk_posn.y - 0.5*width*sin(theta);
break;
case e_rectangle: // rectangle caters for squares (width = height)
and rectangles (width != height);
theta_crit = atan(height/width); // atan2(y,x) = arctangent of y/x
if ((theta >= 0) && (theta <= theta_crit))
{
r = width/(2*cos(theta));
port_posn.x = blk_posn.x + width*0.5;
port_posn.y = blk_posn.y - r*sin(theta);
}
if ((theta > theta_crit) && (theta < (pi - theta_crit)))
{
r = height/(2*sin(theta));
port_posn.x = blk_posn.x + r*cos(theta);
port_posn.y = blk_posn.y - height*0.5;
}
```