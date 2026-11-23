```
// Draw rectangle in text background.
int xRect = (int)sinX;
int yRect = (int)sinY;
int cxRect = (int)szf.Width;
int cyRect = (int)szf.Height;
Rectangle rc;
rc = new Rectangle(xRect, yRect, cxRect, cyRect);
e.Graphics.FillRectangle(brBack, rc);
// Draw string.
e.Graphics.DrawString(str, Font, brFore, sinX, sinY);
```

The bounding box for the text is visible in Figure 12.6. When we specify the location for the text, the drawing coordinate in the DrawString method corresponds with the upper-left corner of the bounding box. Our next sample program, TextAlign, shows how to get eight other alignments.

You might notice that the top of the bounding box contains a blank horizontal area. In the world of digital typography, this is referred to as the internal leading. The term *leading* comes from typesetting as done in the predigital era when cubes holding character images had to be individually placed to form lines of text. Using this printing technology, a typesetter placed a long, thin piece of metal—known as the leading—between the rows of letters to provide the interline spacing. In the world of digital fonts, leading is split into two parts: the internal leading and the external leading. These two names indicate whether or not the leading is included in the reported height.

The interline spacing that the MeasureString method reports works reasonably well in most cases, especially given the small screen size of a typical device such as a Pocket PC that runs .NET Compact Framework programs. Programmers who work in depth with digital font technology may notice that absolute precision in text placement requires an additional element, the external leading value. For many TrueType fonts at smaller sizes, the external leading is zero and so can often be ignored.

# 12.3.3 Text Alignment

The .NET Compact Framework supports four overloads to the DrawString method. One overload positions the text with an (x,y) coordinate pair. We use this overload in all the samples presented up to this point. The second overload positions the text within a rectangle, and it performs word wrapping of the text and clipping to the rectangle. We consider this overload later in this