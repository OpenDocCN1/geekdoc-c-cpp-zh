# 11.1.3.4 Drawing Support for Vector Output

Table 11.4 summarizes the seven methods in the Graphics class that draw vector Graphics objects in the .NET Compact Framework. There are substantially fewer supported vector methods than in the desktop .NET Framework. The vector methods whose names start with Draw draw lines. The vector methods whose names start with Fill fill areas.

# TABLE 11.4: System.Drawing.Graphics Methods for Vector Drawing

| Method | Comment |
| :--- | :--- |
| DrawEllipse | Draws the outline of an ellipse using a pen |
| DrawLine | Draws a straight line using a pen |
| DrawPolygon | Draws the outline of a polygon using a pen |
| DrawRectangle | Draws the outline of a rectangle using a pen |
| FillEllipse | Fills the interior of an ellipse using a brush |
| FillPolygon | Fills the interior of a polygon using a brush |
| FillRectangle | Fills the interior of a rectangle using a brush |

# 11.2 Drawing on the Display Screen

The various System.Drawing classes in the .NET Compact Framework exist for two reasons. The first and most important reason is for output to the display screen. The second reason, which exists to support the first reason, is to enable drawing to bitmaps, which can later be displayed on the display screen.

Taken together, the various classes in the System.Drawing namespace support all three families of graphical output: text, raster, and vector. You can draw text onto the display screen using a variety of sizes and styles of fonts. You can draw with raster functions, including functions that draw icons, functions that draw bitmaps, and functions that fill regions9 or the entire display screen. The third family of graphical functions, vector functions, supports the drawing of lines, polygons, rectangles, and ellipses on the display screen.

9. A region is a set of rectangles. Regions exist primarily to support clipping but can also be used to define an area into which one can draw.