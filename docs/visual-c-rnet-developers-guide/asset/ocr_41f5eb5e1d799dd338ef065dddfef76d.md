The OnPrint() function contains the code required to actually get the printed information out to the printer. This routine also gets called for other print-related tasks, like the Print | Preview command provided by most applications. To view this window, select COLEDBView in Class View, click Overrides in the Properties window, then locate the OnPrint entry. Click the drop-down list box for OnPrint and choose <Add> OnPrint from the list. Listing 8-3 shows the code you'll need to add to the AddPrint() method to enable your application to print.

# Listing 8-3

```
void COLEDBView::OnPrint (CDC* pDC, CPrintInfo* pInfo)
{
 int iRowCount = 1; // Current print row count.
 CString cNumeric; // Text form of numeric data.
 CPen oPen; // Pen for drawing.
 CBrush oBrush; // Brush for shading.
 CFont oTextFont; // Text Font.
 CFont oHeadFont; // Heading Font.
 CFont oColFont; // Column Heading Font.
 LOGFONT lfFont; // Font characteristic structure.
 CSize oFontSize; // Size of a font.
 COLORREF clrRef; // Color structure.
 int iRowPos = 120; // Row position on printed page.
 int iTextHeight = 0; // Current text height.
 CRect oDrawRect; // Drawing area for printer.
 int iRecNumPos; // Record number position.
 int iFoodIDPos; // Food ID position.
 int iNamePos; // Name position.
 int iPricePos; // Price position.
 int iPurchasePos; // Purchase Date position.
 int iQuantityPos; // Quantity position.
 int iStoragePos; // Storage Life position.
 BOOL EndOfRowset = false; // End of the rowset?
 HRESULT hr; // Operation Result
 COleCurrency ProdPrice; // Price of product.
 COleDateTime ProdDate; // Date of purchase.

 // Get the drawing area for our print routine.
 oDrawRect = pInfo->m_rectDraw;

 // Create a pen and select it into our device context.
 clrRef = 0x00000000;
```