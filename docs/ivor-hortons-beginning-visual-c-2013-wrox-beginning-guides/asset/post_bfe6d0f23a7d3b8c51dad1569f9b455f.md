
(continued)

| MEMBER | USAGE |
| :--- | :--- |
| m_rectDraw | A CRect object that defines the usable area of the page in logical coordinates. |
| m_strPageDesc | A CString object containing a format string used by the framework to display page numbers during print preview. |

A CPrintInfo object has the public member functions shown in the following table.

| FUNCTION | DESCRIPTION |
| :--- | :--- |
| SetMinPage( UINT nMinPage ) | The argument specifies the number of the first page of the document. There is no return value. |
| SetMaxPage( UINT nMaxPage ) | The argument specifies the number of the last page of the document. There is no return value. |
| GetMinPage() const | Returns the number of the first page of the document as type UINT. |
| GetMaxPage() const | Returns the number of the last page of the document as type UINT. |
| GetFromPage() const | Returns the number of the first page of the document to be printed as type UINT. This value is set through the print dialog. |
| GetToPage() const | Returns the number of the last page of the document to be printed as type UINT. This value is set through the print dialog. |

When you're printing a document consisting of several pages, you need to figure out how many printed pages the document will occupy, and store this information in the CPrintInfo object to make it available to the framework. You do this in your version of the OnPreparePrinting() member of the current view.

Page numbers are stored as type UINT. To set the number of the first page in the document, you call the SetMinPage() function for the CPrintInfo object, which accepts the page number as the argument. There's no return value. To set the number of the last page, you call SetMaxPage(). If you later want to retrieve these values, you call the GetMinPage() and GetMaxPage() functions for the CPrintInfo object.

The page numbers that you supply are stored in the CPrintDialog object pointed to by the m_pPD member of the CPrintInfo object and displayed in the dialog that pops up when you select File ➤ Print... from the menu. The user can then specify the numbers of the first and last pages that are to be printed. You can retrieve the page numbers entered by the user by calling the GetFromPage() and GetToPage() members of the CPrintInfo object. In each case, the value returned is of type UINT. The dialog automatically verifies that the numbers of the first and last pages to be printed are within the range you supplied by specifying the minimum and maximum pages of the document.

You now know what functions you can implement in the view class to manage printing for yourself, with the framework doing most of the work. You also know what information is available through the CPrintInfo object that is passed to the functions concerned with printing. You'll get a much clearer understanding of the detailed mechanics of printing by implementing a basic multipage print capability for Sketcher documents.

## IMPLEMENTING MULTIPAGE PRINTING

With the mapping mode in Sketcher set to MM_ANISOTROPIC, the unit of measure for the elements and the view extent is one hundredth of an inch. With the unit of size being a fixed physical measure, ideally you want to print objects at their actual size.

With the document size specified as 3000 x 3000 units, you can create documents up to 30 inches square, which spreads over quite a few sheets of paper if you fill the whole area. It requires a little more effort to work out the number of pages necessary to print a sketch than with a typical text document because in most instances you'll need a two-dimensional array of pages to print a complete sketch document.

To avoid overcomplicating the problem, we will assume that you're printing on a normal sheet of paper (either A4 size or 8 1/2 x 11 inches) and that you are printing in portrait orientation (which means the long edge is vertical). With either paper size, you'll print the document in a central portion of the paper measuring 7.5 inches x 10 inches. With these assumptions, you don't need to worry about the actual paper size; you just need to chop the document into 750 x 1000-unit chunks, where a unit is 0.01 inches. For a document larger than one page, you'll divide up the document as illustrated in the example in Figure 17-6.

![](img/a15a882028969bf2beb78a417e3d0eec_854_0.png)

FIGURE 17-6

As you can see, you'll be numbering the pages row-wise, so in this case, pages 1 to 4 are in the first row and pages 5 to 8 are in the second.

### Getting the Overall Document Size

To figure out how many pages a particular document occupies, you need to know how big the sketch is, and for this, you want the rectangle that encloses everything in the document. You can do this easily by adding a function GetDocExtent() to the document class, CSketchDoc. Add the following declaration to the public interface for CSketchDoc:

```
CRect GetDocExtent() const; // Get the bounding rectangle for the whole document
```

The implementation is no great problem. The code for it is:

```
// Get the rectangle enclosing the entire document
CRect CSketchDoc::GetDocExtent() const
{
    if(m_Sketch.empty())
        return CRect( {0,0,1,1} ); // Check for empty sketch
    CRect docExtent( m_Sketch.front()->GetEnclosingRect() ); // Initial doc extent
    for(auto pElement : m_Sketch)
        docExtent.UnionRect( docExtent, pElement->GetEnclosingRect() );
    docExtent.NormalizeRect();
    return docExtent;
}
```

You can add this function definition to the SketchDoc.cpp file.

If the sketch is empty, you return a very small CRect object. The initial size of the document extent is the rectangle enclosing the first element in the list. The process then loops through every element in the document, getting the bounding rectangle for each element and combining it with docExtent. The UnionRect() member of the CRect class calculates the smallest rectangle that contains the two rectangles you pass as arguments, and stores that value in the CRect object for which the function is called. Therefore, docExtent keeps increasing in size until all the elements are contained within it.

### Storing Print Data

The OnPreparePrinting() function in the view class is called by the application framework to enable you to initialize the printing process for your document. The basic initialization that's required is to provide information about how many pages are in the document, which is information that the print dialog will display. You should also store information about the pages that your document requires, so you can use it later in the other view functions involved in the printing process. You can create an object of your own class type in the OnPreparePrinting() member of the view class to store this information and store a pointer to the object in the CPrintInfo object that the framework makes available. I adopted this approach primarily to show you how this mechanism works; in many cases you'll find it easier just to store the data in your view object.

You'll need to store the number of pages running the width of the document, m_nWidths, and the number of rows of pages down the length of the document, m_nLengths. You'll also store the upper-left corner of the rectangle enclosing the document data as a CPoint object, m_DocRefPoint, because you'll need this when you work out the position of a page to be printed by its page number. You can store the filename for the document in a CString object, m_DocTitle, so that you can add it as a title to each page. It will also be useful to record the size of the printable area within the page. The definition of the class to accommodate these is:

```cpp
#pragma once

class CPrintData
{
public:
   UINT printWidth {1000};    // Printable page width - units 0.01 inches
   UINT printLength {1000};   // Printable page length - units 0.01 inches
   UINT m_nWidths;            // Page count for the width of the document
   UINT m_nLengths;           // Page count for the length of the document
   CPoint m_DocRefPoint;      // Top-left corner of the document contents
   CString m_DocTitle;        // The name of the document
};
```

The class definition specifies default values for the printable area that corresponds to an A4 page with half-inch margins all round. You can change this to suit your environment, and, of course, you can change the values programmatically in a CPrintData object.

Of course, you could define a constructor for the class and initialize the values of printWidth and printLength there. However, all the data members are public so you can always set their values directly. The CPrintData class is just a vehicle for packaging data items relating to the printing process so there is no necessity for complicating it. Specifying default values for members obviates the need to write constructors and thus simplifies the class definition.

You can add a new header file with the name PrintData.h to the project by right-clicking the Header Files folder in the Solution Explorer pane and then selecting Add ➤ New Item from the pop-up. You can now enter the class definition in the new file. You don't need an implementation file for this class. Because an object of this class is only going to be used transiently, you don't need to use CObject as a base or to consider any other complication.

The printing process starts with a call to OnPreparePrinting() so I'll explore how you should implement that next.

### Preparing to Print

The Application Wizard has already added versions of OnPreparePrinting(), OnBeginPrinting(), and OnEndPrinting() to CSketchView. The base code provided for OnPreparePrinting() calls DoPreparePrinting() in the return statement, as you can see:

```cpp
BOOL CSketchView::OnPreparePrinting(CPrintInfo* pInfo)
{
   // default preparation
   return DoPreparePrinting(pInfo);
}
```
