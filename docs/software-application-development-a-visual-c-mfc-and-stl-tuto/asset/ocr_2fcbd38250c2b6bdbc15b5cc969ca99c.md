```
void CDiagramEngView::OnPrepareDC(CDC* pDC, CPrintInfo* pInfo)
{
    // TODO: Add your specialized code here and/or call the base class
    // DiagramEng (start)
    CScrollView::OnPrepareDC(pDC, pInfo); // call base class version
    first, CView changed to CScrollView
    if(pDC->IsPrinting())
    {
        ...
    }
    // DiagramEng (end)
}
```

The reader will recall from Chapter 27 that the call to CView::OnPrepareDC() (now CScrollView::OnPrepareDC()) as shown earlier in CDiagramEngView::OnPrepareDC()) was made prior to the conditional section concerning printing (IsPrinting()). This is necessary since "CScrollView overrides OnPrepareDC() and in it calls CDC::SetMapMode() to set the mapping mode and CDC::SetViewportOrg() to translate the viewport origin an amount that equals the horizontal and vertical scroll positions" [3]. In addition, "when CScrollView::OnPrepareDC() returns, the device context's mapping mode is set to the mapping mode specified when SetScrollSizes() is called" [4]; SetScrollSizes() is called in CDiagramEngView::OnInitialUpdate() introduced in the following, defining the mapping mode and the size of the scroll view. Thus, CScrollView::OnPrepareDC() should be called prior to the conditional printing section, as shown earlier, for the correct mapping mode and viewport origin to take effect for printing and print previewing purposes.

```
void CDiagramEngView::OnUpdate(CScrollView* pSender, LPARAM lHint, CObject* pHint)
// DiagramEng: CView changed to CScrollView
{
    // TODO: Add your specialized code here and/or call the base class
    // DiagramEng (start)
    InvalidateRect(NULL); // Invalidates the client area, i.e. forces a redraw on the next WM_PAINT message.
    // DiagramEng (end)
}
```

```
BOOL CDiagramEngView::PreCreateWindow(CREATESTRUCT& cs)
{
    // TODO: Modify the Window class or styles here by modifying
    // the CREATESTRUCT cs
    return CScrollView::PreCreateWindow(cs); // DiagramEng: CView changed to CScrollView
}
```

In addition, the developer should be aware that no changes from CView to CScrollView need to be made to the functions: CDiagramDoc::DeleteOutputBlockView(), CDiagramEngDoc::UpdateCommonOpsToolbar(), and CSystemModel::ValidateModel(). This is the case since within all three functions, a call to GetNextView() is made to obtain a pointer-to-CView, "pView", and because CScrollView is derived from CView, i.e., as it is a kind of CView, then this pointer ("pView") is of the right base type and suffices for the view-based action taken in these functions.