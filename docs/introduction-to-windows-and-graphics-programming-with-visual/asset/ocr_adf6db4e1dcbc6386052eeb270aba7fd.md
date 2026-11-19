# Table 8.7 Listing of the Class CRectangles from TwoDShapes+Classes.h

```
01 /* This is the listing of the CRectangles Class */
02 class CRectangles : public C2DShapes
03 {
04 public:
05 CRectangles (){}
06 void CRectangles::AdjustRectangle (double ht, double wd)
07 {
08 m_NumPnts = 4;
09 m_xBP = 0;
10 m_yBP = 0;
11 m_PointArray[0].m_x = wd/2.; m_PointArray[0].m_y = -ht/2.;
12 m_PointArray[1].m_x = -wd/2.; m_PointArray[1].m_y = ht/2.;
13 m_PointArray[2].m_x = wd/2.; m_PointArray[2].m_y = ht/2.;
14 m_PointArray[3].m_x = wd/2.; m_PointArray[3].m_y = -ht/2.;
15 }
16 void CRectangles::Move (double Mvx, double Mvy)
17 {C2DShapes::Move(Mvx, Mvy);}
18 void CRectangles::DMove (double DMvx, double DMvy)
19 {C2DShapes::DMove(DMvx, DMvy);}
20 void CRectangles::ShowRect(CDC* pDC)
21 {C2DShapes::Show2Dshape (pDC);}
22 void CRectangles::FillRect(CDC* pDC)
23 {C2DShapes::Fill2Dshape(pDC);}
24 void CRectangles::ShowRectPoints(CDC* pDC)
25 {C2DShapes::Show2DPoints(pDC);}
26 void CRectangles::LRotate(double Theta)
27 {C2DShapes::LRotate(Theta);}
28 void CRectangles::GRotate(double Theta, double xRotate, double yRotate)
29 {C2DShapes::GRotate(Theta, xRotate, yRotate);}
30 };
```

the local coordinate system and using the given height and width to set
the coordinate values. The remainder of the function definitions in lines
16–29 of Table 8.7 create the move, rotate and show functions for the
CRectangles class. These functions simply call the C2DShapes functions
previously developed for the same purposes and able to make direct use
of the member variables describing CRectangles objects. We do not
show the CCircles class here but it is structured in the same way as the
CRectangles class and also derived from C2DShapes. Its AdjustCirc
function uses the approach of DrawCirc discussed in Section 5.5 to