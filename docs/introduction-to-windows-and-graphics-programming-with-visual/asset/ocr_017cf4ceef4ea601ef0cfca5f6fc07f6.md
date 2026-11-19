# Table 5.19 Listing of DrawCirce from SimpleDrawCirceView.cpp

```
01 /* This is the listing of DrawCirce */
02 void CSimpleDrawCirceView::DrawCirce(CPoint Center, double Radius)
03 {
04 CClientDC aDC(this);
05 aDC.SelectObject(&m_BluePen);
06 double Phi = 0;
07 int nseg = 50;
08 double DPhi=2.*3.14158/nseg;
09 aDC.MoveTo((int)Center.x+Radius),Center.y);
10 for (int i = 1; i<=nseg; i++) {
11 Phi+=DPhi;
12 int xp = int(Center.x + Radius * cos(Phi));
13 int yp = int(Center.y + Radius * sin(Phi));
14 aDC.LineTo(xp, yp);
15 }
16 }
```

initialized at zero in line 06 and the number of straight-line segments to be used in the circle is set to fifty in line 07. The angular increment DPhi is set in line 08 based on the number of segments (2π/nseg).

Line 09 carries out a move to the Phi = 0 position on the circle. Then the for loop of lines 10–15 moves around the circle, drawing with small straight line segments. Line 11 increments Phi at each step. Lines 12 and 13 set the pixel coordinates xp and yp in accordance with the trigonometric equations in Figure 5.6 while line 14 draws the individual line segments using the LineTo function. Notice that Figure 5.6 is presented in the traditional format with the y axis vertically upward. Of course, the Windows y axis is downward so that actual drawing of the circle by the DrawCirce function proceeds in a clockwise direction in the display window rather than the counter clockwise direction of Figure 5.6.

The organization of data storage for our lines and circles is quite apparent in the listing of the OnDraw function shown in Table 5.20. In the document class CSimpleDrawCirceDoc for this project, we have added the member variables NumCircs, CircCenter and CircRadius to store the number of circles along with the center and radius of each circle. These items are in addition to the member variables for the