```
// -- DRAW CONNECTIONS ----------------
list<CCConnection*>* con_list = GetConnectionList(); // local connection list
list<CCConnection*>* con_list_e = GetConnectionListError(); // local connection list in error (disconnected connections)

// Iterate through the connection list
for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
{
    (*it_con)->DrawConnection(pDC);
}

// Prepare the device context for the disconnected connections.
ModelErrorPenColor(apen_color);
CPen lpen2(PS_SOLID, pen_width, pen_color);
pDC->SelectObject(apen2);

// Iterate through the connection list in error (i.e. disconnected connections)
for(it_con = con_list_e.begin(); it_con != con_list_e.end(); it_con++)
{
    (*it_con)->DrawConnection(pDC);
}

// -- DRAW ANNOTATIONS ----------------
// Iterate through the annotation list
for(it_an = m_lstAnnotation.begin(); it_an != m_lstAnnotation.end(); it_an++)
{
    (*it_an)->DrawAnnotation(pDC);
}

// -- RESET THE PREV. PEN ----------------
pDC->SelectObject(poldPen);
}
```

The DrawAnnotation() function called earlier now needs to be added to the CAnnotation class to actually present each annotation in the list on the screen. Hence, add a public member function to the CAnnotation class with the prototype, void CAnnotation::DrawAnnotation(CDC *pDC), and edit the function as shown.

```
void CAnnotation::DrawAnnotation(CDC *pDC)
{
    // Select the new font
    CFont *pOldFont = pDC->SelectObject(&m_fAnnotationFont);

    // Set the color
    if(m_strColor == "Red")
    {
        pDC->SetTextColor(RGB(255, 0, 0));
    }
    else if(m_strColor == "Green")
    {
        pDC->SetTextColor(RGB(0, 255, 0));
    }
    else if(m_strColor == "Blue")
```