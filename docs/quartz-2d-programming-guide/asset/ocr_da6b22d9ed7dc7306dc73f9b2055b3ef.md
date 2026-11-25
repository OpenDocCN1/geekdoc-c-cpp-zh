```
if (count == 0) {
    printf("%s' needs at least one page!", filename);
    return NULL;
}
return document;
}
```

Here's what the code does:

+   1. Calls the Core Foundation function to create a CFURL object from a CFString object that represents the filename of the PDF file to display.
+   
+   2. Creates a CGPDFDocument object from a CFURL object.
+   
+   3. Gets the number of pages in the PDF so that the next statement in the code can ensure that the document has at least one page.

You can see how to draw a PDF page to a graphics context by looking at the code in Listing 13-2. A detailed explanation for each numbered line of code appears following the listing.

# Listing 13-2 Drawing a PDF page

```
void MyDisplayPDFPage (CGContextRef myContext,
    size_t pageNumber,
    const char *filename)
{
    CGPDFDocumentRef document;
    CGPDFPageRef page;

    document = MyGetPDFDocumentRef (filename); // 1
    page = CGPDFDocumentGetPage (document, pageNumber); // 2
    CGContextDrawPDFPage (myContext, page); // 3
    CGPDFDocumentRelease (document); // 4
}
```

Here's what the code does:

+   1. Calls your function (see Listing 13-1 (page 174)) to create a CGPDFDocument object from a filename you supply.
+   
+   2. Gets the page for the specified page number from the PDF document.
+   
+   3. Draws the specified page from the PDF file by calling the function CGContextDrawPDFPage. You need to supply a graphics context and the page to draw.
+   
+   4. Releases the CGPDFDocument object.

# Creating a Transform for a PDF Page

Quartz provides a function—CGPDFPageGetDrawingTransform—that creates an affine transform by mapping a box in a PDF page to a rectangle you specify. The prototype for this function is: