Figure 17-8 illustrates the correspondence between the printed page area in the device context and the page to be printed in the reference frame of the document data. The diagram shows the expressions for the offsets from the page origin for the printWidth by printLength area where you are going to print the page. You want to print the information from the document in the dashed area shown on the printed page in Figure 17-8, so you need to map the xOrg, yOrg point in the document to the position shown in the printed page, which is displaced from the page origin by the offset values xoffset and yoffset.

By default, the origin in the coordinate system that you use to define elements in the document is mapped to the origin of the device context, but you can change this. The CDC object provides a SetWindowOrg() function for this purpose. This enables you to define a point in the document's logical coordinate system that you want to correspond to the origin in the device context, in this case the point where (0,0) for the printer output will be. It's important to save the old origin that's returned from the SetWindowOrg() function. You must restore the old one when you've finished drawing the current page; otherwise the m_rectDraw member of the CPrintInfo object is not set up correctly when you print the next page.

The point in the document that you want to map to the origin of the page has the coordinates xOrg-xoffset,yOrg-yoffset. This may not be easy to visualize, but remember that by setting the window origin, you're defining the point that maps to the viewport origin. If you think about it, you should see that the xOrg, yOrg point in the document is where you want it on the page.

The complete code for printing a page of the document is:

```
// Print a page of the document
void CSketcherView::OnPrint(CDC* pDC, CPrintInfo* pInfo)
{
    CPrintData* p(static_cast<CPrintData*>(pInfo->m_lpUserData));

    // Output the document filename
    pDC->SetTextAlign(TA_CENTER); // Center the following text
    pDC->TextOut(pInfo->m_rectDraw.right/2, 20, pInfo->m_strDocTitle);
    CString str;
    str.Format(_T("Page %u"), pInfo->m_nCurPage);
    pDC->TextOut(pInfo->m_rectDraw.right/2, pInfo->m_rectDraw.bottom-20, str);
    pDC->SetTextAlign(TA_LEFT); // Left justify text

    // Calculate the origin point for the current page
    int xOrg (static_cast<int>(p->m_DocRefPoint.x + p->printWidth*( (pInfo->m_nCurPage - 1) % (p->m_nWidths))));
    int yOrg (static_cast<int>(p->m_DocRefPoint.y + p->printLength*( (pInfo->m_nCurPage - 1) / (p->m_nWidths))));

    // Calculate offsets to center drawing area on page as positive values
    int xoffset (static_cast<int>((pInfo->m_rectDraw.right - p->m_printWidth)/2));
    int yoffset (static_cast<int>((pInfo->m_rectDraw.bottom - p->m_printLength)/2));

    // Change window origin to correspond to current page and save old origin
    CPoint oldOrg (pDC->SetWindowOrg(xOrg - xoffset, yOrg - yoffset));

    // Define a clip rectangle the size of the printed area
    pDC->IntersectClipRect(xOrg, yOrg, xOrg + p->m_printWidth, yOrg + p->m_printLength);
```