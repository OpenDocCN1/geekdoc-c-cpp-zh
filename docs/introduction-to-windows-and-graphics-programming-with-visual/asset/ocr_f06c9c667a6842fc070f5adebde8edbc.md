```
Table 8.4 (Continued)

01 void C2DShapes::Show2DShape(CDC* pDC)
02 {
03     pDC->MoveTo(int(m_xBP + m_PointArray[0].m_x), int(m_yBP +
04         m_PointArray[0].m_y));
05     for (int i = 1; j < m_NumPnts; j++)
06     {
07         pDC->LineTo(int(m_xBP + m_PointArray[j].m_x), int(m_yBP +
08             m_PointArray[j].m_y));
09     }
10     pDC->LineTo(int(m_xBP + m_PointArray[0].m_x), int(m_yBP +
11         m_PointArray[0].m_y));
12 }

01 void C2DShapes::LRotate(double Theta)
02 {
03     Theta=Theta/57.296;
04     double SinTheta = sin(Theta);     double CosTheta = cos(Theta);
05     for (int i=0; i<m_NumPnts; i++)
06     {
07         double savx = m_PointArray[i].m_x;
08         double savy = m_PointArray[i].m_y;
09         m_PointArray[i].m_x = savx * CosTheta - savy * SinTheta;
10         m_PointArray[i].m_y = savx * SinTheta + savy * CosTheta;
11     }
12 }
```

the function Fill2DShape draws the object and fills its interior. Show2DShape appears in Table 8.4 as an example. There, you can see in line 01 that its only input parameter is a device context pointer to tell Show2DShape where to draw. It then draws the specified 2D object by making use of its m_PointArray for shape definition and by using its base point member variables to position it. Specifically, lines 03 and 04 carry out a MoveTo operation to reach the first point of the object. Notice that the base point coordinates m_xBP and m_yBP are added to the coordinates in m_PointArray in this process. The for loop of lines 05–09 then draws lines for the shape and lines 10 and 11 draw in the last line making the connection back to the first point to close the polygon.

The trigonometric operations required for rotation are included in the functions LRotate and GRotate. The code for LRotate is shown in Table 8.4 and performs local rotations of the 2D object about its coordinate