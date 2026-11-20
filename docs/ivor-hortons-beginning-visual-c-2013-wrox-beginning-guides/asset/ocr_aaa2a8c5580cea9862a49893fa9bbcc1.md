```
if (m_pTempElement)
{
    CRect aRect (m_pTempElement->GetEnclosingRect()); // Get enclosing rectangle
    GetDocument()->AddElement(m_pTempElement); // Add element pointer to sketch

    CClientDC aDC (this); // Create a device context
    OnPrepareDC(aDC); // Get origin adjusted
    aDC.LPtoDP(&aRect); // Convert to client coordinates
    InvalidateRect(aRect); // Get the area redrawn
    m_pTempElement.reset(); // Reset pointer to nullptr
}
}
```

If you now compile and execute Sketcher with these modifications and are lucky enough not to have introduced any typos, it will work correctly, regardless of the scroller position. If you have a mouse wheel, you can scroll a view using that.

# Using MM_LOENGLISH Mapping Mode

The advantage of using the MM_LOENGLISH mapping mode is that it provides drawings in logical units of 0.01 inches, which ensures that the drawing size is the same on displays at different resolutions. This makes the application much more satisfactory from the user's point of view.

You can set the mapping mode in the call to SetScrollSizes() made from the OnInitialUpdate() function in the view class. You also need to specify the total drawing area: if you define it as 3,000 by 3,000, this provides a drawing area of 30 inches by 30 inches, which should be adequate. The default scroll distances for a line and a page are satisfactory, so you don't need to specify those. You can use the Class View to get to the OnInitialUpdate() function and then change it to the following:

```
void CSketcherView::OnInitialUpdate(void)
{
    CScrollView::OnInitialUpdate();

    CSize DocSize (3000,3000); // Document 30x30ins in MM_LOENGLISH
    SetScrollSizes(MM_LOENGLISH, DocSize); // Set mapping mode and document size
}
```

That's all you need to enable the view to work in MM_LOENGLISH. Note that you are not limited to setting the mapping mode once and for all. You can change the mapping mode in a device context at any time and draw different parts of a view using different mapping modes. A function, SetMapMode(), is used to do this, but I won't be going into this any further here. Whenever you create a CClientDC object for the view and call OnPrepareDC(), the device context that it owns has the mapping mode you've set in the OnInitialUpdate() function. That should do it for the program as it stands. If you build Sketcher, you should have scrolling working, with support for multiple views.