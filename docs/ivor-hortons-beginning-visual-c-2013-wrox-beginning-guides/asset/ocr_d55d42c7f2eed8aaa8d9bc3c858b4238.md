The implementations for the Draw() functions for the derived classes also need to be extended in the same way. For the CLine class it is:

```
void CLine::Draw(CDC* pDC, std::shared_ptr<CElement> pElement)
{
    // Create a pen for this object and initialize it
    CPen aPen;
    CreatePen(aPen, pElement);
    // Rest of the function body as before...
}
```

This is a very simple change. The second argument to the CreatePen() function call is the pElement smart pointer that is passed as the second argument to the Draw() function.

You have nearly implemented element highlighting. The derived classes of the CElement class are now able to draw themselves as highlighted when required — you just need a mechanism to cause an element to be selected. So where should you create this? You can determine which element, if any, is under the cursor in the OnMouseMove() handler in the CSketchterView class, so that's obviously the place to expedite the highlighting.

The amendments to the OnMouseMove() handler are as follows:

```
void CSketchterView::OnMouseMove(UINT nFlags, CPoint point)
{
    // Define a Device Context object for the view
    CClientDC aDC (this);    // DC is for this view
    OnPrepareDC(aDC);        // Get origin adjusted
    aDC.DPtoLP(&aPoint);     // Convert point to logical coordinates

    // Verify the left button is down and mouse messages captured
    if((nFlags & MK_LBUTTON) && (this == GetCapture()))
    {
        // Code as before...
    }
    else
    {
        // We are not creating an element, so do highlighting
        auto pOldSelected = mpSelected;
        m_pSelected = GetDocument()->FindElement(point); // Copy previous
        if(m_pSelected != pOldSelected)
        {
            if(m_pSelected
                GetDocument()->UpdateAllViews(nullptr, 0, m_pSelected.get());
            if(pOldSelected)
                GetDocument()->UpdateAllViews(nullptr, 0, pOldSelected.get());
        }
    }
}
```

You must keep track of any previously highlighted element before you store the address of a new one. If there's a new element to be highlighted, you must un-highlight the old one. To do this,