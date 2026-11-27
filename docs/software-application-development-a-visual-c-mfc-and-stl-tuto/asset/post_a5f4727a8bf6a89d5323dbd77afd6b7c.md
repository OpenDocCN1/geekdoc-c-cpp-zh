
In fact, the (constant) function, CScrollView::GetScrollPosition(), “returns the horizontal and vertical positions, in logical coordinates, of the scroll boxes as a CPoint object,” and “this coordinate pair (Δx, Δy) corresponds to the location in the document to which the upper-left corner of the view has been scrolled” [2]. If device rather than logical units is desired, then the function CScrollView::GetDeviceScrollPosition() should be called.

## 28.3 CONVERSION FROM CView TO CScrollView

To make the conversion from the existing CView-based code to the desired CScrollView-based form, the following changes need be made:

- CView should be replaced by CScrollView in two locations in the “DiagramEngView.h” header file
- CView should be replaced by CScrollView in numerous locations in the “DiagramEngView.cpp” source file
- scrolling characteristics need to be set up in the CDiagramEngView::OnInitialUpdate() function.

### 28.3.1 Changes to “DiagramEngView.h”

The “DiagramEngView.h” header file, with the CDiagramEngView class declaration, needs to be changed as indicated in bold in the following, i.e., the base class is now CScrollView and the OnUpdate() prototype is changed; the ellipsis “...” denotes omitted unchanged code.

```
// DiagramEngView.h : interface of the CDiagramEngView class
//
/////////////////////////////////////////////////////////////////////////////
#if !defined(AFX_DIAGRAMENGVIEW_H__F56802D6_1338_49D5_8641_978B85C9C94CF4__INCLUDED_)
#define AFX_DIAGRAMENGVIEW_H__F56802D6_1338_49D5_8641_978B85C9C94CF4__INCLUDED_
#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000
//class CDiagramEngView : public CView
class CDiagramEngView : public CScrollView // DiagramEng: CView changed to CScrollView
{
    // Overrides
    // ClassWizard generated virtual function overrides
    //{{AFX_VIRTUAL(CDiagramEngView)
    virtual void OnUpdate(CScrollView* pSender, LPARAM lHint, CObject* pHint); // DiagramEng: CView changed to CScrollView
    //}}AFX_VIRTUAL
};
/////////////////////////////////////////////////////////////////////////////
//#endif // !defined(AFX_DIAGRAMENGVIEW_H__F56802D6_1338_49D5_8641_978B85C9C94CF4__INCLUDED_)
```

### 28.3.2 Changes to “DiagramEngView.cpp”

The changes to the “DiagramEngView.cpp” source file involve changes to the IMPLEMENT_DYNCREATE macro, the message map section, and the following CDiagramEngView functions (listed in alphabetical order): AssertValid(), Dump(), OnInitialUpdate(), OnKeyDown(), OnLButtonDblClk(), OnLButtonDown(), OnLButtonUp(), OnMouseMove(), OnPrepareDC(), OnUpdate(), and PreCreateWindow().

The IMPLEMENT_DYNCREATE macro is changed as shown in bold in the following, where CView is replaced by CScrollView:

```
IMPLEMENT_DYNCREATE(CDiagramEngView, CScrollView) // DiagramEng: CView
changed to CScrollView
```

The message map section is altered as shown in bold below, where CView is replaced by CScrollView.

```
BEGIN_MESSAGE_MAP(CDiagramEngView, CScrollView) // DiagramEng: CView
changed to CScrollView
//{{AFX_MSG_MAP(CDiagramEngView)
ON_COMMAND(ID_VIEW_ZOOM_IN, OnViewZoomIn)
ON_COMMAND(ID_VIEW_ZOOM_OUT, OnViewZoomOut)
ON_COMMAND(ID_VIEW_AUTO_FIT_DIAGRAM, OnViewAutoFitDiagram)
ON_WM_LBUTTONDOWN()
ON_WM_MOUSEMOVE()
ON_WM_LBUTTONUP()
ON_WM_CONTEXTMENU()
ON_WM_LBUTTONDBLCLK()
ON_WM_KEYDOWN()
//}}AFX_MSG_MAP
// Standard printing commands
ON_COMMAND(ID_FILE_PRINT, CScrollView::OnFilePrint)
// DiagramEng: CView changed to CScrollView
ON_COMMAND(ID_FILE_PRINT_DIRECT, CScrollView::OnFilePrint)
// DiagramEng: CView changed to CScrollView
ON_COMMAND(ID_FILE_PRINT_PREVIEW, CScrollView::OnFilePrintPreview)
// DiagramEng: CView changed to CScrollView
END_MESSAGE_MAP()
```

The aforementioned functions are now changed in the same manner, where CView is replaced by CScrollView, as shown in bold in the following:

```
void CDiagramEngView::AssertValid() const
{
	CScrollView::AssertValid(); // DiagramEng: CView changed to
	CScrollView
}
```

```
void CDiagramEngView::Dump(CDumpContext& dc) const
{
	CScrollView::Dump(dc); // DiagramEng: CView changed to
	CScrollView
}
```

```
void CDiagramEngView::OnInitialUpdate()
{
	CScrollView::OnInitialUpdate(); // DiagramEng: CView changed to
	CScrollView

	// TODO: Add your specialized code here and/or call the base class
	// DiagramEng (start)
	InvalidateRect(NULL); // Invalidates the client area,
		i.e. forces a redraw on the next WM_PAINT message.
// DiagramEng (end)
}
```

```cpp
void CDiagramEngView::OnKeyDown(UINT nChar, UINT nRepCnt, UINT nFlags)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)
    //
    // DiagramEng (end)
    CScrollView::OnKeyDown(nChar, nRepCnt, nFlags); // DiagramEng: CView
    changed to CScrollView
}
void CDiagramEngView::OnLButtonDblClk(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)
    //
    // DiagramEng (end)
    CScrollView::OnLButtonDblClk(nFlags, point); // DiagramEng: CView
    changed to CScrollView
}
void CDiagramEngView::OnLButtonDown(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)
    //
    // DiagramEng (end)
    CScrollView::OnLButtonDown(nFlags, point); // DiagramEng: CView
    changed to CScrollView
}
void CDiagramEngView::OnLButtonUp(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)
    //
    // DiagramEng (end)
    CScrollView::OnLButtonUp(nFlags, point); // DiagramEng: CView
    changed to CScrollView
}
void CDiagramEngView::OnMouseMove(UINT nFlags, CPoint point)
{
    // TODO: Add your message handler code here and/or call default
    // DiagramEng (start)
    //
    // DiagramEng (end)
    CScrollView::OnMouseMove(nFlags, point); // DiagramEng: CView
    changed to CScrollView
}
```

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

The reader will recall from Chapter 27 that the call to CView::OnPrepareDC() (now CScrollView::OnPrepareDC()) as shown earlier in CDiagramEngView::OnPrepareDC() was made prior to the conditional section concerning printing (IsPrinting()). This is necessary since "CScrollView overrides OnPrepareDC() and in it calls CDC::SetMapMode() to set the mapping mode and CDC::SetViewportOrg() to translate the viewport origin an amount that equals the horizontal and vertical scroll positions" [3]. In addition, "when CScrollView::OnPrepareDC() returns, the device context's mapping mode is set to the mapping mode specified when SetScrollSizes() is called" [4]; SetScrollSizes() is called in CDiagramEngView::OnInitialUpdate() introduced in the following, defining the mapping mode and the size of the scroll view. Thus, CScrollView::OnPrepareDC() should be called prior to the conditional printing section, as shown earlier, for the correct mapping mode and viewport origin to take effect for printing and print previewing purposes.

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
