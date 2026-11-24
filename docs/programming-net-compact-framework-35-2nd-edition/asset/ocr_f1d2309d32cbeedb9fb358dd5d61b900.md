```
Brush brText = new SolidBrush(SystemColors.WindowText);
e.Graphics.DrawString("Simple Draw String", Font, brText,
    xDraw, yDraw);

// Highlight origin.
int x = (int)xDraw;
int y = (int)yDraw;
Pen penBlack = new Pen(Color.Black);
e.Graphics.DrawLine(penBlack, x, y, x-8, y);
e.Graphics.DrawLine(penBlack, x, y, x, y-8);
}
```

In this sample, the text is drawn at (10,10), the coordinates assigned to the xDraw and yDraw variables. The second parameter specifies the font to use; in this code, we use the Font property from the formMain form. In later examples, we show several ways to provide total control over the appearance of text.

Our program calls the DrawLine method to draw two lines—one horizontal and one vertical—that intersect at (10,10). The intersection of those two lines shows the default text alignment, at the upper-left corner of the drawn text.

The .NET Compact Framework supports other alignments, as we show later in this chapter. This capability lets you do things such as centering a string over a column of data or centering a text label within a graphical image. This chapter's TextAlign sample shows all nine possible alignments.

# 12.2 Font Selection

We now turn our attention to the subject of fonts. Font selection is the primary way to control text appearance. Windows CE supports two basic font methods: bitmap fonts and TrueType (also known as OpenType, for PostScript compatibility) fonts. A given platform can support one but not both of these font types. The decision about which to support is made by the platform creator and cannot be changed by an application program. Some platforms support bitmap fonts to minimize the size of the operating system image. The benefits of supporting TrueType fonts include the ability to draw scalable fonts and the ability to draw rotated text.

What font support is found on Windows mobile devices? Windows Mobile Professional (Pocket PC) supports TrueType fonts, and has these built in: Tahoma, Courier New and Bookdings. Windows Mobile Standard