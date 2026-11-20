```
case ElementType::CIRCLE:
    return std::make_shared<CCircle>(m_FirstPoint, m_SecondPoint,
                                     color, penWidth);
case ElementType::CURVE:
    return std::make_shared<CCurve>(m_FirstPoint, m_SecondPoint,
                                     color, penWidth);
case ElementType::LINE:
    return std::make_shared<CLine>(m_FirstPoint, m_SecondPoint,
                                    color, penWidth);
default:
    // Something's gone wrong
    AfxMessageBox(_T("Bad Element code"), MB_OK);
    AfxAbort();
    return nullptr;
}
}
```

Each constructor call now passes the pen width as an argument. This is retrieved from the document with the GetPenWidth() function that you added to the document class.

# Exercising the Dialog

You can now build and run the latest version of Sketcher to see how the pen dialog works out. Selecting the Pen + Width menu option or the associated toolbar button displays the dialog so that you can select the pen width. The screen shown in Figure 16-6 is typical of what you might see when the Sketcher program is executing.

![](bbox=[0.09, 0.54, 0.64, 0.88])

FIGURE 16-6