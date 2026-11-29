
**提示** 在处理Windows打印机不兼容问题时，不要让Visual C++让你产生虚假的安全感。诚然，Windows确实通过为打印例程提供一致的编程API，使事情变得容易了一些。你还拥有打印驱动程序支持的优势——至少你不再需要像DOS程序员那样自己编写驱动程序了。然而，优势到此为止。供应商仍然可能提供不可靠的驱动程序，使得让你的应用程序输出看起来正确变得困难。你还会发现，由于数据库应用程序产生的输出相对复杂，这些问题在数据库程序员身上出现得更频繁。仅仅将文本和图形结合起来，同时试图保持各种表格元素的对齐，就可能成为一个问题。可以肯定的是，当你将应用程序从测试环境移到外部世界时，你将遇到大量与打印机相关的问题。即使是世界上最好的测试，也无法帮助你绕过处理设计不良的打印驱动程序或其他各种兼容性问题的问题。

## 为你的应用程序添加打印功能

现在我们已经了解了为数据库应用程序编写打印例程的一些复杂性，让我们来看看解决这些问题的一些方法。幸运的是，在迄今为止一直用作示例的OLE-DB应用程序中，你已经拥有所需的三个函数框架。只需查看COLEDBView类；那里有三个函数：OnPreparePrinting()、OnBeginPrinting()和OnEndPrinting()。

- **OnPreparePrinting()** 帮助你设置打印机并执行任何其他准备任务，例如在查询中保存当前记录号，以便在打印作业完成后可以返回到该位置。
- **OnBeginPrinting()** 帮助你准备设备上下文。将设备上下文视为艺术家的调色板——你使用它来绘制要发送到打印机的信息。在本示例中，我们将多次遇到Windows GDI（图形设备接口）的这一特定部分，因此到我们完成时，你将很好地了解设备上下文的含义。
- **OnEndPrinting()** 帮助你将全局应用程序设置恢复到打印前的状态。例如，这里是你将查询指针返回到打印前记录的地方。

缺少一个函数。我们没有可用于向打印机发送数据的打印例程。我们需要做的第一件事是使用此处显示的属性窗口的重写列表，向程序中添加一个**OnPrint()**函数。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_235_0.png)

OnPrint()函数包含将打印信息实际发送到打印机所需的代码。此例程还用于其他与打印相关的任务，例如大多数应用程序提供的打印 | 预览命令。要查看此窗口，请在类视图中选择COLEDBView，在属性窗口中单击重写，然后找到OnPrint条目。单击OnPrint的下拉列表框，并从列表中选择<添加> OnPrint。清单8-3显示了你需要添加到AddPrint()方法的代码，以使你的应用程序能够打印。

### 清单8-3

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
