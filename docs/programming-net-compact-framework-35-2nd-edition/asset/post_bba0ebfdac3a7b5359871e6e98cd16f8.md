
```csharp
private void
mnuExit_Click(object sender, EventArgs e)
{
    Close();
}
```

```csharp
private Font
CreateRotatedFont(string strFaceName, int ptSize,
    int degRotation, float pixResolution)
{
    // Convert point size to pixel height.
    float flHeight = ((float)ptSize * pixResolution)
        / 72.0f;

    int pixHeight = (int)(flHeight + 0.5f);

    // Set height negative for "Em-Height" (versus
    // "character-cell height" for positive size)
    pixHeight = pixHeight * (-1);

    // Fill in LOGFONT structure.
    var lf = new LogFont();
    lf.CharSet = LogFontCharSet.Default;
    lf.ClipPrecision = LogFontClipPrecision.Default;
    lf.Escapement = 10 * degRotation;
    lf.FaceName = "";
    lf.Height = pixHeight;
    lf.Italic = 0;
    lf.Orientation = 0;
    lf.OutPrecision = LogFontPrecision.Default;
    lf.PitchAndFamily = LogFontPitchAndFamily.Default;
    lf.Quality = LogFontQuality.Default;
    lf.StrikeOut = 0;
    lf.Underline = 0;
    lf.Weight = LogFontWeight.Normal;
    lf.Width = 0;

    return Font.FromLogFont(lf);
}
```

```csharp
private void
formMain_Paint(object sender, PaintEventArgs e)
{
    Graphics g = e.Graphics;

    // Create black brush.
    Brush brBlack = new SolidBrush(Color.Black);

    // Create StringFormat for text drawing details.
    var sf = new StringFormat();
    sf.FormatFlags = StringFormatFlags.NoClip;

    if (!m_bDrawFanBlade) // Normal drawing.
    {
        // Create font for drawing.
        Font font = CreateRotatedFont("", 18,
            m_degTextRotate, g.DpiY);

        g.DrawString(this.Text, font, brBlack, m_xDraw,
            m_yDraw, sf);
    }
    else
    {
        int cIncrement;
        cIncrement = (m_degTextRotate == 0) ?
            20 : m_degTextRotate;

        for (int i = 0; i < 360; i += cIncrement)
        {
            // Create font for drawing.
            Font font = CreateRotatedFont("", 18, i, g.DpiY);

            g.DrawString(this.Text, font, brBlack, m_xDraw,
                m_yDraw, sf);
        }
    }
}
```

```csharp
private void
textAngle_TextChanged(object sender, EventArgs e)
{
    int angle;

    try
    {
        angle = int.Parse(textAngle.Text);
    }
    catch
    {
        MessageBox.Show("Integers Only", "RotateText");
        textAngle.Text = m_degTextRotate.ToString();
        return;
    }
    m_degTextRotate = angle;
}
```

```csharp
private void
mnuRedraw_Click(object sender, EventArgs e)
{
    Invalidate();
}
```

```csharp
private void
mnuFanBlade_Click(object sender, EventArgs e)
{
    // Set drawing flag.
    m_bDrawFanBlade = true;

    // Force redraw.
    Invalidate();
    Update();

    // Reset drawing flag.
    m_bDrawFanBlade = false;
}

private void
mnuAnimate_Click(object sender, EventArgs e)
{
    // Store current value.
    int degTextRotateTemp = m_degTextRotate;

    // Use degrees as rotational increment.
    int cIncrement;
    cIncrement = (m_degTextRotate == 0) ?
    20 : m_degTextRotate;

    for (int i = 0; i < 360; i += cIncrement)
    {
        m_degTextRotate = i;
        Invalidate();
        Update();
    }

    // Reset current value.
    m_degTextRotate = degTextRotateTemp;
    Invalidate();
    Update();
}
} // Class
```

## 12.3 Placing Text

In a graphical world, text is treated as a graphical object. This has some nice benefits. You can freely mix text and graphical images together. You can also use several fonts together to create a richer style of output. The drawback to this added power is that some effort is required to coordinate the placement of the various graphical objects in the available drawing area. By contrast, a console-style application can send its text to an output window, where automatic word wrapping and automatic scrolling take the worry out of creating text output. In a graphical environment, you—the programmer—must measure the space that text occupies. The reward for this effort is total control in text placement.

Even if you are drawing only text, with no other kind of graphical object, you still have some work to do. For example, drawing multiple lines of text requires you to calculate the height of each line of text so that you can position each line the correct distance from the previous line. For this and other text-measuring tasks, the .NET Compact Framework provides the MeasureString method, which resides in the Graphics class. We discuss this next.

### 12.3.1 Text Size and the MeasureString Method

Most people have looked at text their entire lives. Yet, using text to read and write is not the same as managing the display of graphical text. If you look closely at individual characters—for example, the letter G—you see a very complicated piece of artwork that a font designer spent many hours perfecting. To efficiently deal with text without getting lost in each glyph, graphics programmers simplify a text string.

We handle graphical text in terms of an imaginary bounding box that surrounds the text string. To place graphical text, we organize the placement of the bounding box within the drawing area, relative to other text and nongraphical objects. This simplification is the basis of all efforts to measure the size of text in a graphics system.

The MeasureString method returns the width and height of a text string by providing a SizeF structure. The F at the end of the structure name indicates that the structure contains floating-point values (a Hungarian-like suffix). For our purposes, SizeF has two interesting properties:

```csharp
public float Width {get; set;}
public float Height {get; set;}
```

The MeasureString method returns the height and width for a specified string drawn with a given font. To calculate the bounding box,

4. A glyph is the graphical image of a character. Display and printer driver writers, among others, use this term to make sure that the output—the mapping from the character in a font on a specific device—looks correct. Two images of the letter A—one drawn with 10-point Arial and the other with 12-point Arial—represent two glyphs but the same character code.

we specify both the character string and the font to be used in drawing the string. Here is the definition of the MeasureString method:

```csharp
public SizeF MeasureString(
 string text,
 Font font);
```

### 12.3.2 A Sample Program: MeasureString

The MeasureString method is simple, so the accompanying sample program is also simple. The greatest challenge is that the bounding box size is always provided as floating-point values. You must create conversion logic if your text-drawing code interacts with other code that uses integer coordinates. Among other things, this includes mouse input coordinates and the coordinates for drawing vector or raster graphics.

To make our sample more interesting, we add font selection logic from the FontPicker sample that appeared earlier in this chapter. A text box allows the user to type in some text. As shown in Figure 12.6, the sample draws white text on a black background to highlight the size and placement of the bounding box. We also went a little crazy with some line drawing to illustrate the relationship between the reported height and width and the resulting text. Listing 12.4 provides a fragment of the code in the Paint event handler for measuring and drawing the string.

![](img/bf92d391bea708e23aaa0fb3cdafba5b_673_0.png)

FIGURE 12.6: MeasureString Illustrating Exactly What Is Being Measured

### LISTING 12.4: Fragment Showing the Call to the MeasureString Method

```csharp
string str = this.Text;
Brush brFore = new SolidBrush(SystemColors.Window);
Brush brBack = new SolidBrush(SystemColors.WindowText);

// Upper-left corner of text box.
float startX = (float)(labelWidth.Right/5);
float startY = (float)(labelHeight.Bottom + 12);

SizeF szf = e.Graphics.MeasureString(str, Font);

// Draw rectangle in text background.
int xRect = (int)startX;
int yRect = (int)startY;
int cxRect = (int)szf.Width;
int cyRect = (int)szf.Height;
Rectangle rc;
rc = new Rectangle(xRect, yRect, cxRect, cyRect);
e.Graphics.FillRectangle(brBack, rc);
// Draw string.
e.Graphics.DrawString(str, Font, brFore, startX, startY);
```

The bounding box for the text is visible in Figure 12.6. When we specify the location for the text, the drawing coordinate in the DrawString method corresponds with the upper-left corner of the bounding box. Our next sample program, TextAlign, shows how to get eight other alignments.

You might notice that the top of the bounding box contains a blank horizontal area. In the world of digital typography, this is referred to as the internal leading. The term leading comes from typesetting as done in the predigital era when cubes holding character images had to be individually placed to form lines of text. Using this printing technology, a typesetter placed a long, thin piece of metal—known as the leading—between the rows of letters to provide the interline spacing. In the world of digital fonts, leading is split into two parts: the internal leading and the external leading. These two names indicate whether or not the leading is included in the reported height.

The interline spacing that the MeasureString method reports works reasonably well in most cases, especially given the small screen size of a typical device such as a Pocket PC that runs .NET Compact Framework programs. Programmers who work in depth with digital font technology may notice that absolute precision in text placement requires an additional element, the external leading value. For many TrueType fonts at smaller sizes, the external leading is zero and so can often be ignored.

### 12.3.3 Text Alignment

The .NET Compact Framework supports four overloads to the DrawString method. One overload positions the text with an (x,y) coordinate pair. We use this overload in all the samples presented up to this point. The second overload positions the text within a rectangle, and it performs word wrapping of the text and clipping to the rectangle. We consider this overload later in this
