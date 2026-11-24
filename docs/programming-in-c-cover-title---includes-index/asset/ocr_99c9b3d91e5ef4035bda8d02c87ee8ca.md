# ## E.3.2 Stylish Line Drawing

Architectural, engineering and other graphical applications generally require the lines of different styles (like dashed, center, dotted, etc.), thickness and colors to be drawn. For example, an engineering drawing may require dotted lines to indicate the hidden edges of an object or center lines to indicate axes of a hollow cylinder. The style and the thickness of the line can be set by using the function setlinestyle, and the color of a drawing can be set by using the function setcolor. After setting the line style and color, the functions line, linerel and lineto can be used to draw lines. These functions draw lines according to the current color, style and the thickness settings.

# ## E.3.2.1 Setting the Pattern and Thickness of the Line

The function setlinestyle can be used to set the line style and its thickness. The prototype of the function setlinestyle is void setlinestyle(int linestyle, unsigned pattern, int thickness); and is present in the header file graphics.h. The important points about the function setlinestyle are as follows:

+   1. The function setlinestyle sets the style for all the lines drawn by the functions line, lineto, linerel, rectangle, drawpoly, etc.

+   2. The parameter linestyle specifies the line style. Various line style constants enumerated in the header file graphics.h are listed in Table E.2.

| Line style constant | Value |
|---|---|
| SOLID_LINE | 0 |
| DOTTED_LINE | 1 |
| CENTER_LINE | 2 |
| DASHED_LINE | 3 |
| USERBIT_LINE | 4 |

+   3. The second parameter pattern is applicable only for the user-defined lines, i.e. if the first parameter is USERBIT_LINE or its equivalent value.

+   4. The thickness parameter can be one of the two enumerated constants NORM_WIDTH having a value of 1 or THICK_WIDTH having a value of 3. The former corresponds to line thickness of one pixel (normal lines) while the latter corresponds to line thickness of three pixels (thick lines).

+   5. If invalid inputs are given to the function setlinestyle, the function graphresult returns -11 and the current line style remains unchanged.

# ## E.3.2.2 Setting the Color

The current drawing color can be set by using the function setcolor. The prototype of the function setcolor is void setcolor(int color). The important points about the function setcolor are as follows:

+   1. The function setcolor sets the current drawing color to color.

+   2. The parameter color can be one of the enumerated color constants or its equivalent value listed in Table E.3.