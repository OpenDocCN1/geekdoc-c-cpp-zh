![](bbox=[0.403, 0.093, 0.722, 0.339])

Like the rectangle, you can draw an ellipse using a RECT or CRect object it would fit in. The syntax you would use is:

```
BOOL Ellipse(LPCRECT lpRect);
```

Here is an example:

```
void CExoView::OnDraw(CDC* pDC)
{
    CRect Recto(328, 125, 48, 25);
    pDC->Ellipse(&Recto);
}
```

![](bbox=[0.323, 0.543, 0.792, 0.792])

A circle is an ellipse whose all points have the same distance with regards to a central point.

Practical Learning: Drawing Ellipses