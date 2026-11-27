```
int shift_left = 0; // shift left arrow port graphic
int shift_up = 0; // shift up arrow port graphic
int shift_right = 0; // shift right arrow port graphic
int shift_down = 0; // shift down arrow port graphic
double d; // half the length of the longest port
triangle side
double width; // block width
CPoint pt_array[3]; // array of pts to draw the port graphic
CString sMsg; // main msg string
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.
// Msg. box
sMsg.Format("\n CPort::DrawPort( ), m_ePortArrowDirec = %d\n",
m_ePortArrowDirec);
//AfxMessageBox(sMsg, nType, nIDhelp);
// Get block width using the m_rRefToBlock
width = m_rRefToBlock.GetBlockShape().GetBlockWidth();
d = 0.05*width; // d as a percentage of block width
// Switch on EPortArrowDirection m_ePortArrowDirec
switch(m_ePortArrowDirec)
{
case e_left_arrow:
pt_array[0].x = m_ptPortPosition.x + 0.5*d;
pt_array[0].y = m_ptPortPosition.y + d;
pt_array[1].x = m_ptPortPosition.x - 0.5*d;
pt_array[1].y = m_ptPortPosition.y;
pt_array[2].x = pt_array[0].x;
pt_array[2].y = m_ptPortPosition.y - d;
// Shift pts as desired
if(shift_left)
{
for(i=0;i<3;i++)
{
pt_array[i].x = pt_array[i].x - 0.5*d;
}
}
break;
case e_up_arrow:
pt_array[0].x = m_ptPortPosition.x - d;
pt_array[0].y = m_ptPortPosition.y + 0.5*d;
pt_array[1].x = m_ptPortPosition.x;
pt_array[1].y = m_ptPortPosition.y - 0.5*d;
pt_array[2].x = m_ptPortPosition.x + d;
pt_array[2].y = pt_array[0].y;
// Shift pts as desired
if(shift_up)
{
for(i=0;i<3;i++)
{
pt_array[i].y = pt_array[i].y + 0.5*d;
}
}
break;
```