```
CGPDFContextBeginPage (pdfContext, &pageRect);
// 7
myDrawContent (pdfContext);
// 8
CGPDFContextEndPage (pdfContext);
// 9
CGContextRelease (pdfContext);
// 10
CFRelease(pageDictionary);
// 11
CFRelease(boxData);
}
```

Here's what the code does:

+   1. Takes as parameters a rectangle that specifies the size of the PDF page and a string that specifies the filename.

+   2. Creates a CFString object from a filename passed to the function MyCreatePDFFile.

+   3. Creates a CFURL object from the CFString object.

+   4. Creates an empty CFDictionary object to hold metadata. The next two lines add a title and creator. You can add as many key-value pairs as you'd like using the function CFDictionarySetValue. For more information on creating dictionaries, see CFDictionary Reference.

+   5. Creates a PDF graphics context, passing three parameters:

+   • A CFURL object that specifies a location for the PDF data.

+   • A pointer to a rectangle that defines the default size and location of the PDF page. The origin of the rectangle is typically (0, 0). Quartz uses this rectangle as the default bounds of the page media box. If you pass NULL, Quartz uses a default page size of 8.5 by 11 inches (612 by 792 points).

+   • A CFDictionary object that contains PDF metadata. Pass NULL if you don't have metadata to add.

You can use the CFDictionary object to specify output intent options—intent subtype, condition, condition identifier, registry name, destination output profile, and a human-readable text string that contains additional information or comments about the intended target device or production condition. For more information about output intent options, see CGPDFContext Reference.

+   6. Creates a CFDictionary object to hold the page boxes for the PDF page. This example sets the media box.

+   7. Signals the start of a page. When you use a graphics context that supports multiple pages (such as PDF), you call the function CGPDFContextBeginPage together with CGPDFContextEndPage to delineate the page boundaries in the output. Each page must be bracketed by calls to CGPDFContextBeginPage and CGPDFContextEndPage. Quartz ignores all drawing operations performed outside a page boundary in a page-based context.

+   8. Calls an application-defined function to draw content to the PDF context. You supply your drawing routine here.

+   9. Signals the end of a page in a page-based graphics context.

+   10. Releases the PDF context.

+   11. Releases the page dictionary.