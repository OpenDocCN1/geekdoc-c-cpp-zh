# Figure 13-3 A PDF page rotated 90 degrees to the right

![](bbox=[0.192, 0.135, 0.612, 0.452])

Listing 13-3 shows a function that creates an affine transform for a PDF page using the parameters passed to the function, applies the transform, and then draws the PDF page. A detailed explanation for each numbered line of code appears following the listing.

# Listing 13-3 Creating an affine transform for a PDF page

```
void MyDrawPDFPageInRect (CGContextRef context,
    CGPDFPageRef page,
    CGPDFBox box,
    CGRect rect,
    int rotation,
    bool preserveAspectRatio)
{
    CGAffineTransform m;

    m = CGPDFPageGetDrawingTransform (page, box, rect, rotation,
        preserveAspectRatio); // 1

    CGContextSaveGState (context); // 2
    CGContextConcatCTM (context, m); // 3
    CGContextClipToRect (context, CGPDFPageGetBoxRect (page, box)); // 4
    CGContextDrawPDFPage (context, page); // 5
    CGContextRestoreGState (context); // 6
}
```

Here's what the code does:

+   1. Creates an affine transform from the parameters supplied to the function.
+   2. Saves the graphics state.