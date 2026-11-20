the comment delimiters (/* */) from the second parameter name; otherwise, your function won't compile. The default implementation comments out the parameter names because you may not need to refer to them in your code. Because you use the pInfo parameter, you must uncomment it; otherwise, the compiler reports it as undefined.

You don't need to add anything to the OnBeginPrinting() function in the Sketcher program, but you'd need to add code to allocate any GDI resources, such as pens, if they were required throughout the printing process. You would then delete these as part of the clean-up process in OnEndPrinting().

# # Preparing the Device Context

At the moment, the Sketcher program calls OnPrepareDC(), which sets up the mapping mode as MM_ANISOTROPIC to take account of the scaling factor. You must make some additional changes so that the device context is properly prepared in the case of printing:

```
```cpp
void CSketchView::OnPrepareDC(CDC* pDC, CPrintInfo* pInfo)
{
    int scale = m_Scale;                 // Store the scale locally
    if(pDC->IsPrinting())
        scale = 1;                       // If we are printing, set scale to 1

    CScrollView::OnPrepareDC(pDC, pInfo);
    CSketchDoc* pDoc = GetDocument();
    pDC->SetMapMode(MM_ANISOTROPIC);     // Set the map mode
    pDC->SetDocScale = pDoc->GetDocSize(); // Get the document size
    pDC->SetWindowExt(DC::GetDocSize()); // Now set the window extent

    // Get the number of pixels per inch in x and y
    int xPixels = pDC->GetDeviceCaps(LOGPIXELSX);
    int yPixels = pDC->GetDeviceCaps(LOGPIXELSY);

    // Calculate the viewport extent in x and y
    int xExtent = (DCsize.cx*scale*xPixels)/100;
    int yExtent = (DCsize.cy*scale*yPixels)/100;

    pDC->SetViewportExt(xExtent, yExtent); // Set viewport extent
}
```
```

This function is called by the framework for output to the printer as well as to the screen. You should make sure that a scale of 1 is used to set the mapping from logical coordinates to device coordinates when you're printing. If you left everything as it was, the output would be at the current view scale, but you'd need to take account of the scale when calculating how many pages you need, and how you set the origin for each page.

You determine whether or not you have a printer device context by calling the IsPrinting() member of the current CDC object, which returns TRUE if you are printing. All you need to do when you have a printer device context is set the scale to 1. Of course, you must change the statements lower down that use the scale value so that they use the local variable scale rather than the m_Scale member of the view. The values returned by the calls to GetDeviceCaps() with the arguments LOGPIXELSX and LOGPIXELSY return the number of logical points per inch in the x and