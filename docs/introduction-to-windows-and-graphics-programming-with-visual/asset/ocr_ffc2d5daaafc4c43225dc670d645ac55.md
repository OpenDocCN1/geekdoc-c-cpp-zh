# Table 4.1 Listing of the OnDraw function from FirstWinView.cpp

```
01 /* This is the OnDraw function for FirstWin */
02 void CFirstWinView::OnDraw(CDC* pDC)
03 {
04    CFirstWinDoc* pDoc = GetDocument();
05    ASSERT_VALID(pDoc);    // if (!pDoc) return;
06    // TODO: add draw code for native data here
07    int CenterX, CenterY, BoxW, BoxH;
08    CenterX = 400;
09    CenterY = 100;
10    BoxW = 150;
11    BoxH = 150;
12    pDC->MoveTo(CenterX - BoxW/2, CenterY - BoxH/2);
13    pDC->LineTo(CenterX + BoxW/2, CenterY - BoxH/2);
14    pDC->LineTo(CenterX + BoxW/2, CenterY + BoxH/2);
15    pDC->LineTo(CenterX - BoxW/2, CenterY + BoxH/2);
16    pDC->LineTo(CenterX - BoxW/2, CenterY - BoxH/2);
17    pDC->SetPixel(CenterX, CenterY, 0);
18    int StartTextX, StartTextY;
19    StartTextX = 50;
20    StartTextY = 50;
21    CString Buffer;
22    Buffer.Format(_T("Hello Windows World!"));
23    pDC->TextOut(StartTextX, StartTextY, Buffer);
24    Buffer.Format(_T("This is a Box and a Dot!"));
25    pDC->TextOut(StartTextX, StartTextY + 50, Buffer);
26    Buffer.Format(_T("The Dot is at %d, %d", CenterX, CenterY);
27    pDC->TextOut(StartTextX, StartTextY + 100, Buffer);
28 }
```

GetDocument function, OnDraw can then access data for its operations by using the document pointer. In this example, we are not yet using a document for data storage and so line 04 is not a necessity although it is automatically furnished. The statements in line 05 are present to confirm that a document has been appropriately associated with the window.

The homemade code in OnDraw that draws the picture and writes the text into the program window begins by declaring and initializing several integer variables in lines 07–11. These variables represent the center location and the height and width of the box to be drawn into the window. The coordinate system used is the default Windows graphics coordinate system where the values are in pixel units and the origin of