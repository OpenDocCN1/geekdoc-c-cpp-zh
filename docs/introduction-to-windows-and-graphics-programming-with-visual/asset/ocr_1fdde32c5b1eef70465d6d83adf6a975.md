# Table 11.9 Listing of OnDraw from Touch2DShapesView.cpp

```
01 /* This is a listing of OnDraw */
02 void CTouch2DShapesView::OnDraw(CDC* pDC)
03 {
04     CTouch2DShapesDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc);    // if(pDoc) return;
06     // TODO: add draw code for native data here
07     if(pDoc->JustStarting == "Yes") {
08         StartUpDisplay();
09         m_SaveShape1 = pDoc->Shape1;
10     }
11     pDoc->JustStarting = "No";
12     pDoc->Shape1.GRotate(m_DeltaAngle.m_RotateCenter.x,m_RotateCenter.y);
13     pDoc->Shape1.IDMove(m_DeltaPoint.x, m_DeltaPoint.y);
14     m_DeltaPoint.x = 0;  m_DeltaPoint.y = 0;  m_DeltaAngle = 0;
15     pDC->SelectObject(&m_BlackPen);
16     pDC->Shape1.ZoomShow2DShape(pDC, m_ZoomMult);
17 }
```

Rotate gestures are, of course, expected during execution of the Touch2DShapes project. When a rotate gesture is detected, the OnGestureRotate function presented in Table 11.10 continually interacts with the call to GRotate shown in the OnDraw function at line 13. The member variables m_DeltaAngle and m_RotateCenter are updated by OnGestureRotate at each cycle. Since the angular rotation of the GRotate function was established in degrees, we use m_DeltaAngle in degrees and perform a conversion from radians to degrees in line 05 of OnGestureRotate in Table 11.10. Line 06 is intended to set m_SavdBlAngle to zero during the initial detection of a rotate gesture and line 07 continually updates the change in angle (m_DeltaAngle) as the rotation gesture proceeds. Lines 08 and 09 limit the magnitude of m_DeltaAngle to avoid spurious motions and then line 10 saves the current angle for use in the next cycle of OnGestureRotate during the rotation gesture. Finally, line 11 records m_RotateCenter as the rotation center point and line 12 calls the redraw function. You should notice that calls to the global rotate function GRotate at line 12 of OnDraw