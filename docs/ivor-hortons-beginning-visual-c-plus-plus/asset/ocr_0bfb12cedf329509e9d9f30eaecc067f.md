With coordinate systems other than those provided by the `MM_ISOTROPIC` and `MM_ANISOTROPIC` mapping modes, the window extent and the viewport extent are fixed by the mapping mode and can’t be changed. Calling the functions `SetWindowExt()` or `SetViewportExt()` in the CDC object to change them has no effect, although you can still move the position of (0,0) in your logical reference frame by calling `SetWindowOrg()` or `SetViewportOrg()`. However, for a given document size that is expressed by the window extent in logical coordinate units, you can adjust the scale at which elements are displayed by setting the viewport extent appropriately. By using and setting the window and viewport extents, you can get the scaling done automatically.

# Setting the Document Size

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

# Setting the Mapping Mode

You can set the mapping mode to `MM_ANISOTROPIC` in an override for the inherited `OnPrepareDC()` function in the `CSketchView` class. This function is always called for any `WM_PAINT` message, and you have arranged to call it when you draw temporary objects in the mouse message handlers; however, you have to do a little more than just set the mapping mode.

You’ll need to create the function override in `CSketchView` before you can add the code. Just open the Properties window for the `CSketchView` class and click the Overrides toolbar button. You can then add the override by selecting `OnPrepareDC` from the list and clicking on <Add> `OnPrepareDC`