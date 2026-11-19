# Table 11.7 Listing of ZoomShow2DShape from TwoDShapes+ZClasses.h

```
01 /* This is a listing of ZoomShow2DShape */
02 void C2DShapes::ZoomShow2DShape(CDC* pDC, double Zoom )
03 {
04    pDC->MoveTo(int(m_xBP + Zoom * m_PointArray[0].m_x), int(m_yBP +
05       Zoom * m_PointArray[0].m_y));
06    for (int j = 1; j < m_NumPts; j++)
07    {
08       pDC->LineTo(int(m_xBP + Zoom * m_PointArray[j].m_x), int(m_yBP +
09          Zoom * m_PointArray[j].m_y));
10    }
11    pDC->LineTo(int(m_xBP + Zoom * m_PointArray[0].m_x), int(m_yBP +
12       Zoom * m_PointArray[0].m_y));
13 }
```

loop of lines 06–10 draws lines to the remaining points on the shape, again multiplying each of the local coordinates by the factor Zoom. Finally, lines 11 and 12 close the shape by drawing a line back to its first point including the zoom multiplication. In this way, the size of the object is increased (or decreased) relative to its base point. Notice that the base point location has not been adjusted by the zoom multiplication so that this serves only as a local zoom.

The two other zooming/display functions ZoomShow2DPoints and ZoomFill2DShape follow the pattern of the coding shown in Table 11.7 for ZoomShow2DShape. Those functions can be seen as desired in the development environment for this Touch2DShapes project. We will continue to explore the code for Touch2DShapes by looking at its OnNewDocument function as shown in Table 11.8. There you can see that, as in recent examples, we are using a JustStarting variable (line 07) and that we then define the simple shape much as we did for the demonstration projects of Chapter 8. Line 08 declares PointArray and lines 09–13 fill the array with the local shape coordinates. Line 14 then defines the object Shape1 using PointArray and line 15 moves Shape1 to its initial position at (500, 150) in window coordinates.

We now consider the OnDraw function of Table 11.9 recalling that OnDraw not only provides the initial display but also is continually cycled as gestures occur. You can see in lines 07–11 that we execute a