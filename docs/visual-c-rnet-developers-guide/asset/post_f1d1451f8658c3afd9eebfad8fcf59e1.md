
**Tip** Don't allow Visual C++ to lull you into a false sense of security when it comes to printer incompatibility problems when working with Windows. Sure, Windows does make things a little easier by providing a consistent programming API for print routines. You also have the advantage of print driver support—at least you won't have to write your own drivers anymore, as programmers under DOS did. However, the advantages end there. A vendor can still provide a flaky driver that makes it difficult to get the output from your application looking right. You'll also find that these problems occur more often to the database programmer because of the relative complexity of the output a database application produces. Just adding text and graphics together while trying to maintain the alignment of various table elements can be a problem. Suffice it to say you're going to run into a wealth of printer-related problems when you move your application from the test environment to the outside world. Even the best testing in the world won't help you get around the problems of dealing with poorly designed print drivers or other kinds of compatibility problems.

## Adding Print Capabilities to Your Application

Now that we've looked at some of the complexities of writing a print routine for your database application, let's look at some ways to solve these problems. Fortunately, you already have three of the function shells you need in the OLE-DB application we've been using for example purposes up to this point. Just look at the COLEDBView class; there are three functions: OnPreparePrinting(), OnBeginPrinting(), and OnEndPrinting().

- **OnPreparePrinting()** Helps you to get your printer set up and to do any other preparatory tasks, like saving the current record number in the query so that you can return there after the print job completes.
- **OnBeginPrinting()** Helps you to prepare the device context. Think of the device context as an artist's palette—you use it to draw the information you want to send to the printer. We'll run into this particular part of the Windows GDI (Graphics Device Interface) quite often in this example, so you'll have a good idea of what a device context is all about by the time we're done.
- **OnEndPrinting()** Helps you to restore global application settings to their preprint condition. For example, this is where you'd return the query pointer to its preprint record.

One function is missing. We don't have a print routine to use to send data to the printer. The first thing we'll need to do is add an **OnPrint()** function to the program using the Overrides listing of the Properties window shown here.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_235_0.png)

The OnPrint() function contains the code required to actually get the printed information out to the printer. This routine also gets called for other print-related tasks, like the Print | Preview command provided by most applications. To view this window, select COLEDBView in Class View, click Overrides in the Properties window, then locate the OnPrint entry. Click the drop-down list box for OnPrint and choose <Add> OnPrint from the list. Listing 8-3 shows the code you'll need to add to the AddPrint() method to enable your application to print.

### Listing 8-3

```cpp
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
 oPen.CreatePen(PS_SOLID, 2, clrRef);
 pDC->SelectObject(&oPen);

 // Create a brush and select it into our device context.
 clrRef = 0x00C0C0C0;
 oBrush.CreateSolidBrush(clrRef);
 pDC->SelectObject(&oBrush);

 // Create a heading font and select it into our device context.
 oHeadFont.CreatePointFont(240, "Arial", pDC);
 pDC->SelectObject(&oHeadFont);

 // Display our heading.
 oFontSize = pDC->GetOutputTextExtent("The ABC Company");
 pDC->Ellipse(500,
     iRowPos - (oFontSize.cy / 2) - 10,
     oDrawRect.Width() - 500,
     iRowPos + (oFontSize.cy / 2) + 10);
 pDC->SetBkMode(TRANSPARENT);
 pDC->TextOut((oDrawRect.Width() - oFontSize.cx) / 2,
     iRowPos - (oFontSize.cy / 2) - 10,
     "The ABC Company");
 pDC->SetBkMode(OPAQUE);

 // Create the appropriate space.
 oHeadFont.GetLogFont(&lfFont);
 iRowPos = abs(lfFont.lfHeight) + 175;

 // Create a text font.
 oTextFont.CreatePointFont(120, "Arial", pDC);

 // Get the current text font height.
 oTextFont.GetLogFont(&lfFont);
 iTextHeight = abs(lfFont.lfHeight) + 10;

 // Create a font for displaying column headings.
 lfFont.lfWeight = 700; // Make it bold, normal is 400.
 oColFont.CreateFontIndirect(&lfFont);
 pDC->SelectObject(&oColFont);

 // Compute the column spacings.  Set the first column to 1/2 inch.
 iRecNumPos = int (oDrawRect.Width() / 17);
 iFoodIDPos = iRecNumPos + 150 + pDC->GetOutputTextExtent ("###").cx;
 iNamePos = iFoodIDPos + 150 + pDC->GetOutputTextExtent ("XXXXXXXXXX").cx;
 iPricePos = iNamePos + 150 + pDC->GetOutputTextExtent ("Perishable").cx;
 iPurchasePos = iPricePos + 150 + pDC->GetOutputTextExtent ("$00.00").cx;
 iQuantityPos = iPurchasePos + 150 + pDC->GetOutputTextExtent ("Purchase Date").cx;
 iStoragePos = iQuantityPos + 150 + pDC->GetOutputTextExtent ("Quantity").cx;

 // Display the column headings.
 pDC->TextOut (iRecNumPos, iRowPos, "###");
 pDC->TextOut (iFoodIDPos, iRowPos, "Food ID");
 pDC->TextOut (iNamePos, iRowPos, "Name");
 pDC->TextOut (iPricePos, iRowPos, "Price");
 pDC->TextOut (iPurchasePos, iRowPos, "Purchase Date");
 pDC->TextOut (iQuantityPos, iRowPos, "Quantity");
 pDC->TextOut (iStoragePos, iRowPos, "Storage Life");

 // Create a space between the column heading and the text.
 iRowPos += iTextHeight;
 pDC->MoveTo (iRecNumPos, iRowPos);
 pDC->LineTo (oDrawRect.Width() - iRecNumPos, iRowPos);
 iRowPos += 20;

 // Select our text font into the device context.
 pDC->SelectObject (&oTextFont);

 // Determine the row height.
 iTextHeight = 20 + pDC->GetOutputTextExtent ("Xy").cy;

 // Move to the first row.
 m_pSet->MoveFirst ();

 // Print the records in a loop.
 while (!EndOfRowset)
 {
     // Display the current record number.
     itoa(iRowCount, cNumeric.GetBuffer(10), 10);
     cNumeric.ReleaseBuffer(-1);
     pDC->TextOut(iRecNumPos, iRowPos, cNumeric);

     // Print the data.
     pDC->TextOut(iFoodIDPos, iRowPos, m_pSet->m_FoodsFood_ID);
     pDC->TextOut(iNamePos, iRowPos, m_pSet->m_Name);
     ProdPrice = COleCurrency(m_pSet->m_Price);
     pDC->TextOut(iPricePos,
         iRowPos,
         _T("$" + ProdPrice.Format(0, LANG_USER_DEFAULT)));
     ProdDate = COleDateTime(m_pSet->m_Purchase);
     pDC->TextOut(iPurchasePos,
         iRowPos,
         ProdDate.Format(0, LANG_USER_DEFAULT));
     itoa(m_pSet->m_Quantity, cNumeric.GetBuffer(10), 10);
     cNumeric.ReleaseBuffer(-1);
     pDC->TextOut(iQuantityPos, iRowPos, cNumeric);
     itoa(m_pSet->m_Storage_Life, cNumeric.GetBuffer(10), 10);
     cNumeric.ReleaseBuffer(-1);
     pDC->TextOut(iStoragePos, iRowPos, cNumeric);

     // Advance the row.
     iRowPos += iTextHeight;
     iRowCount++;
     hr = m_pSet->MoveNext();

     // See if this is the last row.
     if (hr == DB_S_ENDOFROWSET)
     {
         // If so, end the printing loop.
         EndOfRowset = true;
         break;
     }
 }
 // Perform the default action
```
