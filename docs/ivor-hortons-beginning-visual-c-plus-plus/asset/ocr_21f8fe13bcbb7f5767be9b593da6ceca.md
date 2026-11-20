```
m_Color = aColor;
    m_String = aString;        // Make a copy of the string

    m_EnclosingRect = rect;
    m_EnclosingRect.NormalizeRect();
}
```

You set the pen width to 1, and store the color and the text string to be displayed. The second parameter is the rectangle in which the text is to be displayed, so this is stored as the enclosing rectangle.

# Creating a Text Element

After the element type has been set to TEXT, a text object should be created at the cursor position whenever you click the left mouse button and enter the text you want to display. You therefore need to display the dialog that permits text to be entered in the OnLButtonDown() handler, but only when the element type is TEXT. Add the following code to this handler in the CSketchView class:

```
void CSketchView::OnLButtonDown(UINT nFlags, CPoint point)
{
    CClienDC dc(this);        // Create a device context
    OnPrepareDC(&dc);        // Get origin adjusted
    dc.DPtoLP(&point);        // convert point to Logical
    // In moving mode, so drop the element
    if (m_MoveMode)
    {
        m_MoveMode = false;    // Kill move mode
        m_pSelected = nullptr;    // De-select element
        GetDocument()->UpdateAllViews(nullptr); // Redraw all the views
        return;
    }

    CSketchDoc* pDoc = GetDocument(); // Get a document pointer
    if (pDoc->GetElementType() == TEXT)
    {
        CTextDialog dlg;
        if (dlg.DoModal() == IDOK)
        {
            // Exit OK so create a text element
            CSize textExtent = dc.GetTextExtent(dlg.m_TextString);
            CRect rect(point, textExtent);    // Create enclosing rectangle
            CText* pTextElement = new CText(
                dlg.m_TextString, rect, pDoc->GetElementColor());

            // Add the element to the document
            pDoc->AddElement(pTextElement);

            // Get all views updated
            pDoc->UpdateAllViews(nullptr, 0, pTextElement);
        }
    }

    m_FirstPoint = point;    // Record the cursor position
    SetCapture();            // Capture subsequent mouse messages
}
```