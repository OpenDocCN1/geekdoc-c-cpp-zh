
```cpp
// ITERATE THROUGH ALL CONNECTIONS
for(it_con = m_lstConnection.begin(); it_con != m_lstConnection.end();
    it_con++)
{
    // Compare head point
    ptHead = (*it_con)->GetConnectionPointHead();
    if(ptHead.x > ptMax.x)
    {
        ptMax.x = ptHead.x;
    }
    if(ptHead.y > ptMax.y)
    {
        ptMax.y = ptHead.y;
    }

    // Compare tail point
    ptTail = (*it_con)->GetConnectionPointTail();
    if(ptTail.x > ptMax.x)
    {
        ptMax.x = ptTail.x;
    }
    if(ptTail.y > ptMax.y)
    {
        ptMax.y = ptTail.y;
    }

    // Compare connection's bend points
    list<CPoint> &lstBendPoints = (*it_con)->GetConnectionBendPointsList();
    for(it_pt = lstBendPoints.begin(); it_pt != lstBendPoints.end();
        it_pt++)
    {
        // Ellipse surrounds the bend point with radius r (pt_rad).
        ptTemp.x = (*it_pt).x + pt_rad;
        ptTemp.y = (*it_pt).y + pt_rad;
        if(ptTemp.x > ptMax.x)
        {
            ptMax.x = ptTemp.x;
        }
        if(ptTemp.y > ptMax.y)
        {
            ptMax.y = ptTemp.y;
        }
    }
}
return ptMax;
```

The function simply iterates through the list of blocks, connections, and connection bend points, retrieving their (x, y) coordinate locations, making a comparison with the current extremum coordinates (xc, yc), "ptMax.x" and "ptMax.y", and updating them appropriately. For blocks, the block width and height are added to the block position denoting the extreme point of the block and a comparison made. For connection bend points, a distance equal to the radius of the bend point's ellipse is added to the bend point coordinates and a comparison made. Thereafter, the pseudo extreme point (CPoint), "ptMax", is updated and returned. The extreme point is described as being "pseudo" extreme since the xc and yc components defining the point may be updated independently from different diagram entities. For example, given two diagram entities' coordinates (x1, y1) and (x2, y2), if x1 > x2 and y1 > y2, then the pseudo extreme point, "ptMax", has coordinates (x2, y2) = (x1, y1).

## 27.5 AUGMENTING THE CDiagramEngView OnPrepareDC() FUNCTION

The purpose of the OnPrepareDC() function is to allow the developer to (1) adjust attributes of the device context as needed for the specified page, e.g., setting of the mapping mode, (2) perform print-time pagination, and (3) send escape codes to the printer on a page-by-page basis [3]. Here, the first two actions will be taken: setting of the mapping mode and performing print-time pagination. The OnPrepareDC() function needs to be overridden and added to the CDiagramEngView class by the developer and edited as follows:

- 1. Invoke the ClassWizard and choose the Message Maps tab.
- 2. Select CDiagramEngView as both the Class Name and as the Object ID.
- 3. Select OnPrepareDC() in the Messages box and click Add Function to add the function.
- 4. Edit the function as shown in first chain up in the CView base class version of the function, CView::OnPrepareDC(), passing the "pDC" and "pInfo" arguments of type CDC* and CPrintInfo*, respectively, and then to perform the relevant printing-related actions.

```cpp
void CDiagramEngView::OnPrepareDC(CDC* pDC, CPrintInfo* pInfo)
{
	// TODO: Add your specialized code here and/or call the base class
	// Diagram::Eng (start)
	CView::OnPrepareDC(pDC, pInfo); // call base class version first

	if (pDC->IsPrinting())
	{
		int i; // row index
		int j; // col index
		int originX; // x-coord of viewport origin
		int originY; // y-coord of viewport origin
		int page_no; // page number calculated
		int pageHeight; // page height in dots
		int pageWidth; // page width in dots
		int val = 0; // loop-breaking value

		// SET MAPPING MODE
		pDC->SetMapMode(MM_ISOTROPIC);

		// PAGE DIMS IN DOTS
		pageHeight = pDC->GetDeviceCaps(VERTRES);
		pageWidth = pDC->GetDeviceCaps(HORZRES);

		// LOOP THROUGH ROWS AND COLS AND DETERMINE ORIGIN
		COORDS
		for (j=0; j<m_nPagesWide; j++)
		{
			for (i=0; i<m_nPagesHigh; i++)
			{
				page_no = j*m_nPagesHigh + i + 1; // add 1, since
				// m_nCurPage is an element of [1,n] (starts from 1).

				// Compare current and calculated pages
				if(pInfo->m_nCurPage == page_no)
				{
					originX = pageWidth*j; // column multiples of
					// pageWidth
					originY = pageHeight*i; // row multiples of pageHeight
					val = -1;
					break; // break from i loop
				}
			}
			if(val == -1)
			{
				break; // break from j loop
			}
		}
		// SET VIEWPORT ORIGIN
		// Think: "Pull origin left and up by originX and originY,
		// leaving the appropriate portion of the document on the current
		// printing page".
		pDC->SetViewportOrg(-originX, -originY);
	}
	// DiagramEng (end)
}
```

Initially, the base class version of the OnPrepareDC() function, CView::OnPrepareDC(), is called and allows the base class implementation to execute first. This is important when a view class is derived from CScrollView, which will be done in the following chapter.

As an aside, 'CScrollView overrides OnPrepareDC() and in it calls CDC::SetMapMode() to set the mapping mode and CDC::SetViewportOrg() to translate the viewport origin an amount that equals the horizontal and vertical scroll positions' [4]. Hence, if CScrollView::OnPrepareDC() were called after the IsPrinting() section, then the mapping mode and viewport origin would not be correctly set for printing and print preview purposes when in the context of a scrolling view.

Then, within the printing section (IsPrinting()), the mapping mode is set to MM_ISOTROPIC, and then the page width and height are obtained via calls to GetDeviceCaps() passing the HORZRES and VERTRES arguments to get the number of pixels, effectively printer dots, horizontally and vertically, respectively. Thereafter, the viewport origin coordinates are determined based on the current page being printed, 'm_nCurPage()', the page width ('pageWidth') and height ('pageHeight'), and the number of pages high ('m_nPagesHigh') and wide ('m_nPagesWide') required to present the diagram for printing or print preview. Finally, the viewport origin is set via a call to SetViewportOrg() such that the correct page will appear at print-time (IsPrinting() = TRUE). Figure 27.2 shows a sample diagrammatic representation of the algorithm in OnPrepareDC() used to determine the viewport origin for multiple page printing, where 'm_nPagesWide' and 'm_nPagesHigh' are four and three, respectively, and the loop indices and page numbers are shown.

![](img/6111abe16905abce988c6281cdf49178_881_0.png)

FIGURE 27.2 A sample diagrammatic representation of the algorithm used to set the viewport origin for a multiple page print or print preview instance, with “m_nPagesWide” and “m_nPagesHigh” set to 4 and 3, respectively.

## 27.6 AUGMENTING THE CDiagramEngView OnDraw() FUNCTION

The OnDraw() function of the CDiagramEngView class is shown in the following to take a pointer-to-CDC (CDC *pDC) and call DrawSystemModel() of the CSystemModel class; in its current form, no provision is made as to whether drawing is being performed for the screen, the printer, or print preview; and hence, no scaling of the diagram model is present.

```cpp
void CDiagramEngView::OnDraw(CDC* pDC)
{
    CDiagramEngDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    // TODO: add draw code for native data here

    // DiagramEng (start)
    pDoc->GetSystemModel()->DrawSystemModel(pDC);
    // DiagramEng (end)
}
```

The OnDraw() function should be augmented as shown in the following to first set the window dimensions, followed by a scaling of the window dimensions to create an enlarged viewport in preparation for printing and print preview. The setting of the window and viewport extents and origins, to affect the transformation, is discussed in Section 27.3.1, and the scaling used based upon the different resolutions of the screen and printer is explained in Section 27.3.2.

```cpp
void CDiagramEngView::OnDraw(CDC* pDC)
{
    CDiagramEngDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    // TODO: add draw code for native data here

    // DiagramEng (start)
```
