
The way in which logical coordinates are transformed to device coordinates is dependent on the following parameters, which you can set:

| PARAMETER | DESCRIPTION |
| :--- | :--- |
| Window Origin | The logical coordinates of the upper left corner of the window. You set this by calling the function CDC::SetWindowOrg(). |
| Window Extent | The size of the window specified in logical coordinates. You set this by calling the function CDC::SetWindowExt(). |
| Viewport Origin | The coordinates of the upper left corner of the window in device coordinates (pixels). You set this by calling the function CDC::SetViewportOrg(). |
| Viewport Extent | The size of the window in device coordinates (pixels). You set this by calling the function CDC::SetViewportExt(). |

The viewport referred to here has no physical significance by itself; it serves only as a parameter for defining how coordinates are transformed from logical coordinates to device coordinates.

Remember the following:

- Logical coordinates (also referred to as page coordinates) are determined by the mapping mode. For example, the MM_LOENGLISH mapping mode has logical coordinates in units of 0.01 inches, with the origin in the upper left corner of the client area, and the positive y-axis direction running from bottom to top. These are used by the device context drawing functions.

- Device coordinates (also referred to as client coordinates in a window) are measured in pixels in the case of a window, with the origin at the upper left corner of the client area, and with the positive y-axis direction from top to bottom. These are used outside a device context — for example, for defining the position of the cursor in mouse message handlers.

- Screen coordinates are measured in pixels and have the origin at the upper left corner of the screen, with the positive y-axis direction from top to bottom. These are used for getting or setting the cursor position.

The formulae used by Windows to convert from logical coordinates to device coordinates are:

```
xDevice=(xLogical-xWindowOrg)*xViewportExt/xWindowExt+xViewportOrg
yDevice=(yLogical-yWindowOrg)*yViewportExt/yWindowExt+yViewportOrg
```

With coordinate systems other than those provided by the `MM_ISOTROPIC` and `MM_ANISOTROPIC` mapping modes, the window extent and the viewport extent are fixed by the mapping mode and can’t be changed. Calling the functions `SetWindowExt()` or `SetViewportExt()` in the CDC object to change them has no effect, although you can still move the position of (0,0) in your logical reference frame by calling `SetWindowOrg()` or `SetViewportOrg()`. However, for a given document size that is expressed by the window extent in logical coordinate units, you can adjust the scale at which elements are displayed by setting the viewport extent appropriately. By using and setting the window and viewport extents, you can get the scaling done automatically.

## Setting the Document Size

You need to maintain the size of the document in logical units in the document object. You can add a protected data member, `m_DocSize`, to the `CSketchDoc` class definition to store the size of the document:

```
CSize m_DocSize; // Document size
```

You will also want to access this data member from the view class, so add a public function to the `CSketchDoc` class definition as follows:

```
CSize GetDocSize() const // Retrieve the document size { return m_DocSize; }
```

You must initialize the `m_DocSize` member in the constructor for the document; modify the implementation of `CSketchDoc()` as follows:

```
CSketchDoc::CSketchDoc() : m_Element(LINE) , m_Color(BLACK) , m_PenWidth(0) , m_DocSize(CSize(3000,3000)) { // TODO: add one-time construction code here }
```

You’ll be using notional `MM_LOENGLISH` coordinates, so you can treat the logical units as increments of 0.01 inches, and the value set gives you an area of 30 square inches to draw on.

## Setting the Mapping Mode

You can set the mapping mode to `MM_ANISOTROPIC` in an override for the inherited `OnPrepareDC()` function in the `CSketchView` class. This function is always called for any `WM_PAINT` message, and you have arranged to call it when you draw temporary objects in the mouse message handlers; however, you have to do a little more than just set the mapping mode.

You’ll need to create the function override in `CSketchView` before you can add the code. Just open the Properties window for the `CSketchView` class and click the Overrides toolbar button. You can then add the override by selecting `OnPrepareDC` from the list and clicking on <Add> `OnPrepareDC` in the adjacent column. You are now able to type the code directly into the Editor pane. The implementation of OnPrepareDC() is as follows:

```
void CSketchView::OnPrepareDC(CDC* pDC, CPrintInfo* pInfo)
{
  CScrollView::OnPrepareDC(pDC, pInfo);
  CSketchDoc* pDoc = GetDocument();
  pDC->SetMapMode(MM_ANISOTROPIC); // Set the map mode
  CSize DocSize = pDoc->GetDocSize(); // Get the document size

  pDC->SetWindowExt(DocSize); // Now set the window extent

  // Get the number of pixels per inch in x and y
  int xLogPixels = pDC->GetDeviceCaps(LOGPIXELSX);
  int yLogPixels = pDC->GetDeviceCaps(LOGPIXELSY);

  // Calculate the viewport extent in x and y
  int xExtent = (DocSize.cx*m_Scale*xLogPixels)/100;
  int yExtent = (DocSize.cy*m_Scale*yLogPixels)/100;

  pDC->SetViewportExt(xExtent,yExtent); // Set viewport extent
}
```

The override of the base class function is unusual here in that you have left in the call to CScrollView::OnPrepareDC() and added the modifications after it, rather than where the comment in the default code suggests. If the class was derived from CView, you would replace the call to the base class version because it does nothing, but in the case of CScrollView, this isn't the case. You need the base class function to set some attributes before you set the mapping mode. Don't make the mistake of calling the base class function at the end of the override version, though — if you do, scaling won't work.

The CDC member function GetDeviceCaps() supplies information about the device with which the device context is associated. You can get various kinds of information about the device, depending on the argument you pass to the function. In this case the arguments LOGPIXELSX and LOGPIXELSY return the number of pixels per logical inch in the x and y directions, respectively. These values are equivalent to 100 units in your logical coordinates.

You use these values to calculate the x and y values for the viewport extent, which you store in the local variables xExtent and yExtent, respectively. The document extent along an axis in logical units, divided by 100, gives the document extent in inches. If this is multiplied by the number of logical pixels per inch for the device, you get the equivalent number of pixels for the extent. If you then use this value as the viewport extent, you get the elements displayed at a scale of one to one. If you simplify the equations for converting between device and logical coordinates by assuming that the window origin and the viewport origin are both (0,0), they become the following:

xDevice=xLogical*xViewportExt/xWindowExt

yDevice=yLogical*yViewportExt/yWindowExt

If you multiply the viewport extent values by the scale (stored in m_Scale), the elements are drawn according to the value of m_Scale. This logic is exactly represented by the expressions for the x and y viewport extents in your code. The simplified equations, with the scale included, are as follows:

xDevice=xLogical*\frac{xViewportExt*m_Scale}{xWindowExt}

yDevice=yLogical*\frac{yViewportExt*m_Scale}{yWindowExt}

You should be able to see from this that a given pair of device coordinates varies in proportion to the scale value. The coordinates at a scale of three are three times the coordinates at a scale of one. Of course, as well as making elements larger, increasing the scale also moves them away from the origin.

That's all you need in order to scale the view. Unfortunately, at the moment scrolling won't work with scaling, so you need to see what you can do about that.

## Implementing Scrolling with Scaling

CScrollView just won't work with the MM_ANISOTROPIC mapping mode, so clearly you must use another mapping mode to set up the scrollbars. The easiest way to do this is to use MM_TEXT, because in this case the units of logical coordinates are the same as the client coordinates — pixels, in other words. All you need to do, then, is figure out how many pixels are equivalent to the logical document extent for the scale at which you are drawing, which is easier than you might think. You can add a function to CScrollView to take care of the scrollbars and implement it to work out the number of pixels corresponding to the logical document extent. Right-click the CSketchView class name in Class View and add a public function, ResetScrollSizes(), with a void return type and no parameters. Add the code to the implementation, as follows:

```
void CSketchView::ResetScrollSizes(void)
{
    CClientDC dc(this);
    PrepareDC(&dc); // Set up the device context
    CSize DocSize = GetDocument()->GetDocSize(); // Get the document size
    dc.LPtoDP(&DocSize); // Get the size in pixels
    SetScrollSizes(MM_TEXT, DocSize); // Set up the scrollbars
}
```

After creating a local CClientDC object for the view, you call OnPrepareDC() to set up the MM_ANISOTROPIC mapping mode. Because this takes scaling into account, the LPtoDP() member of the CDC object converts the document size stored in the local variable DocSize to the correct number of pixels for the current logical document size and scale. The total document size in pixels defines how large the scrollbars must be in MM_TEXT mode — remember, MM_TEXT logical coordinates are in pixels. You can then get the SetScrollSizes() member of CScrollView to set up the scrollbars based on this by specifying MM_TEXT as the mapping mode.
