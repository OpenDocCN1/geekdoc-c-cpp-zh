# 7.3.4 Making use of m_VGrid and m_HGrid

We now have everything in place for the final programming which will display grid size changes and which will allow the snap-to-grid operations to take place at the adjustable grid size. The pixel grid is displayed, of course, in the OnDraw function of the class CSnapDrawView as indicated in Table 7.2. This program code is very similar to that shown earlier in Table 5.24. There is a set of nested for loops from line 07 to line 11 that displays the pixels. The only modification required has been to change the increment in each of these loops from the fixed value of ten by introducing the m_VGrid and m_HGrid variables.

In addition to displaying the pixels properly for the adjustable grid size, the program must also “snap” to the new pixel positions. This requires a change to the NearestGridPoint member function as shown in Table 7.3. This has a similar form to that shown previously in Table 5.26. In this case there is again a set of nested for loops from line 08 to line 23 that must be incremented by m_HGrid and m_VGrid in lines 08 and 10, respectively. In addition, there is an statement in the

```
Table 7.2 Listing of OnDraw from SnapDrawView.cpp (Ver. 2.0)

01 /* This is the Listing of OnDraw */
02 void CSnapDrawView::OnDraw(CDC* pDC)
03 {
04     CSnapDrawDoc* pDoc = GetDocument();
05     ASSERT_VALID(pDoc); //(pDoc)return;
06     // TODO: add draw code for native data here
07     for (int xp=0;xp<1000; xp += m_HGrid) {
08     for (int yp=0;yp<800;yp += m_VGrid) {
09     pDC->SetPixel(xp,yp,0);
10     }
11     }
12     pDC->SelectObject(&m_BluePen);
13     for (int i=0; i < pDoc->NumLines; i++) {
14     pDC->MoveTo(pDoc->PPoint[i]);
15     pDC->LineTo(pDoc->LPoint[i]);
16     }
17 }
```