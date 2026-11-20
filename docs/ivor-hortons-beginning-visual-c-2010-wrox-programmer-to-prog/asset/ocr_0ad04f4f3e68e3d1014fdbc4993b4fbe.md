If you multiply the viewport extent values by the scale (stored in m_Scale), the elements are drawn according to the value of m_Scale. This logic is exactly represented by the expressions for the x and y viewport extents in your code. The simplified equations, with the scale included, are as follows:

```
xDevice=xLogical*xViewportExt*m_Scale
xWindowExt

yDevice=yLogical*yViewportExt*m_Scale
yWindowExt
```

You should be able to see from this that a given pair of device coordinates varies in proportion to the scale value. The coordinates at a scale of three are three times the coordinates at a scale of one. Of course, as well as making elements larger, increasing the scale also moves them away from the origin.

That's all you need in order to scale the view. Unfortunately, at the moment scrolling won't work with scaling, so you need to see what you can do about that.

# Implementing Scrolling with Scaling

CScrollView just won't work with the MM_ANISOTROPIC mapping mode, so clearly you must use another mapping mode to set up the scrollbars. The easiest way to do this is to use MM_TEXT, because in this case the units of logical coordinates are the same as the client coordinates — pixels, in other words. All you need to do, then, is figure out how many pixels are equivalent to the logical document extent for the scale at which you are drawing, which is easier than you might think. You can add a function to CSketchView to take care of the scrollbars and implement it to work out the number of pixels corresponding to the logical document extent. Right-click the CSketchView class name in Class View and add a public function, ResetScrollSizes(), with a void return type and no parameters. Add the code to the implementation, as follows:

```
void CSketchView::ResetScrollSizes(void)
{
    CClientDC dc(this);
    PrepareDC(&dc);            // Set up the device context
    CSize DocSize = GetDocument()->GetDocSize(); // Get the document size
    dc.LPtoDP(&DocSize);       // Get the size in pixels
    SetScrollSizes(MM_TEXT, DocSize); // Set up the scrollbars
}
```

After creating a local CClientDC object for the view, you call OnPrepareDC() to set up the MM_ANISOTROPIC mapping mode. Because this takes scaling into account, the LPtoDP() member of the ADC object converts the document size stored in the local variable DocSize to the correct number of pixels for the current logical document size and scale. The total document size in pixels defines how large the scrollbars must be in MM_TEXT mode — remember, MM_TEXT logical coordinates are in pixels. You can then get the SetScrollSizes() member of CScrollView to set up the scrollbars based on this by specifying MM_TEXT as the mapping mode.