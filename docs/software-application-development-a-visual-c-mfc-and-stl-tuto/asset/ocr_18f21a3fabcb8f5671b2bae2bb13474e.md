```
lower_dot_top_left.x = (int) (upper_dot_top_left.x);
lower_dot_top_left.y = (int) (blk_posn.y - 0.18*width);
lower_dot_bottom_right.x = (int) (upper_dot_bottom_right.x);
lower_dot_bottom_right.y = (int) (blk_posn.y - 0.10*width);

// Chain up to CBlock for primitive drawing
CBlock::DrawRectangleBlock(pDC);

// Create a pen
pen_width = GetPenWidth();
pen_color = GetPenColor();
CPen iPen(PS_SOLID, pen_width, pen_color);

// Set the new pen as the drawing obj.
CPen *pOldPen = pDC->SelectObject(&iPen);

// Draw the vinculum of the "divide" sign.
pDC->MoveTo(pt[0]);
pDC->LineTo(pt[1]);

// Draw the line segments of the "multiply (X)" sign.
pDC->MoveTo(pt[2]);
pDC->LineTo(pt[3]);
pDC->MoveTo(pt[4]);
pDC->LineTo(pt[5]);

// Draw the line segment separating the "divide" and "multiply"
// signs.
pen_color = RGB(120,120,120); // set the color to grey
CPen iNewPen(PS_SOLID, pen_width, pen_color); // create a new pen
// with the new color
pDC->SelectObject(&iNewPen); // select the new pen
pDC->MoveTo(pt[6]);
pDC->LineTo(pt[7]);

// Draw the upper and lower dots
pDC->SelectObject(&iPen); // select the old pen using
// "iPen".
pDC->Ellipse(upper_dot_top_left.x, upper_dot_top_left.y,
upper_dot_bottom_right.x, upper_dot_bottom_right.y);
pDC->Ellipse(lower_dot_top_left.x, lower_dot_top_left.y,
lower_dot_bottom_right.x, lower_dot_bottom_right.y);

// Declare and create the brush, and fill in the ellipses (dots)
pen_color = GetPenColor(); // get the blue color again
CBrush iSolidBrush(pen_color); // create a brush with the pen
color
CBrush *pOldBrush = pDC->SelectObject(&iSolidBrush);
pDC->Ellipse(upper_dot_top_left.x, upper_dot_top_left.y,
upper_dot_bottom_right.x, upper_dot_bottom_right.y);
pDC->Ellipse(lower_dot_top_left.x, lower_dot_top_left.y,
lower_dot_bottom_right.x, lower_dot_bottom_right.y);

// Reset the prev. pen and brush
pDC->SelectObject(pOldPen);
pDC->SelectObject(pOldBrush);
}
```