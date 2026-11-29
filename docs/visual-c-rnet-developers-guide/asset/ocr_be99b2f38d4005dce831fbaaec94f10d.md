```
// Compute the column spacings.  Set the first column to 1/2
inch.
iRecNumPos = int (oDrawRect.Width() / 17);
iFoodIDPos = iRecNumPos + 150 + pDC->
>GetOutputTextExtent ("###").cx;
iNamePos = iFoodIDPos + 150 + pDC->
>GetOutputTextExtent ("XXXXXXXXXX").cx;
iPricePos = iNamePos + 150 + pDC->
>GetOutputTextExtent ("Perishable").cx;
iPurchasePos = iPricePos + 150 + pDC->
>GetOutputTextExtent ("$00.00").cx;
iQuantityPos = iPurchasePos +
150 + pDC->GetOutputTextExtent ("Purchase Date").cx;
iStoragePos = iQuantityPos +
150 + pDC->GetOutputTextExtent ("Quantity").cx;
```

```
// Display the column headings.
pDC->TextOut (iRecNumPos, iRowPos, "###");
pDC->TextOut (iFoodIDPos, iRowPos, "Food ID");
pDC->TextOut (iNamePos, iRowPos, "Name");
pDC->TextOut (iPricePos, iRowPos, "Price");
pDC->TextOut (iPurchasePos, iRowPos, "Purchase Date");
pDC->TextOut (iQuantityPos, iRowPos, "Quantity");
pDC->TextOut (iStoragePos, iRowPos, "Storage Life");
```

```
// Create a space between the column heading and the text.
iRowPos += iTextHeight;
pDC->MoveTo (iRecNumPos, iRowPos);
pDC->LineTo (oDrawRect.Width() - iRecNumPos, iRowPos);
iRowPos += 20;
```

```
// Select our text font into the device context.
pDC->SelectObject (&oTextFont);
```

```
// Determine the row height.
iTextHeight = 20 + pDC->GetOutputTextExtent ("Xy").cy;
```

```
// Move to the first row.
m_pSet->MoveFirst ();
```

```
// Print the records in a loop.
while (!EndOfRowset)
```