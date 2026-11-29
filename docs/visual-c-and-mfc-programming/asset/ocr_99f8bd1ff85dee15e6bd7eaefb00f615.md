```
// Bottom Triangle
// Pt[0] = CPoint(95, 155);
// Pt[1] = CPoint(125, 215);
// Pt[2] = CPoint(155, 155);

pBrush = pDC->SelectObject(&BrushYellow);
pDC->Polygon(Pt, 3);

// Right Triangle
// Pt[0] = CPoint(170, 80);
// Pt[1] = CPoint(170, 140);
// Pt[2] = CPoint(230, 110);

pBrush = pDC->SelectObject(&BrushBlue);
pDC->Polygon(Pt, 3);

pDC->SelectObject(pBrush);
}
```

![](bbox=[0.39, 0.35, 0.72, 0.66])

If you had declared a CBrush variable using the default constructor, you can initialize it with a color by calling the CBrush::CreateSolidBrush() method. Its syntax is:

```
BOOL CreateSolidBrush(COLORREF crColor);
```

This member function can be used in place of the second constructor. It takes the same type of argument, a color as crColor and produces the same result. Here is an example:

```
void CExoView::OnDraw(CDC* pDC)
{
	CExoDoc* pDoc = GetDocument();
	ASSERT_VALID(pDoc);

	CBrush BrushOlive;
	CBrush *pBrush;
}
```