because readers must strain their eyes to read the text. Properly spaced text makes readers—and their eyes—happier than poorly spaced text does.

| Method | Comment |
|---|---|
| DrawString | Draws a single line of text using a specified font and text color |
| MeasureString | Calculates the width and height of a specific character string using a specific font |

# 11.1.3.3 Drawing Support for Raster Output

Table 11.3 summarizes the methods of the Graphics class that draw raster data. We define raster graphics as those functions that operate on an array of pixels. Two of the listed functions copy an icon (DrawIcon) or a bitmap (DrawImage) to a drawing surface. The other two methods fill a rectangular area with the color of an indicated brush. We discuss the details of creating and drawing with bitmaps later in this chapter.

| Method | Comment |
|---|---|
| Clear | Accepts a color value and uses that value to fill the entire surface of a window or the entire surface of a bitmap |
| DrawIcon | Draws an icon at a specified location. An icon is a raster image created from two rectangular bitmap masks. The DrawIcon method draws an icon by applying one of the masks to the drawing surface, using a Boolean AND operation, followed by the use of the XOR operator to apply the second mask to the drawing surface. The benefit of icons is that they allow portions of an otherwise rectangular image to display the screen behind the icon. The disadvantage of icons is that they are larger than comparable bitmaps and also slower to draw |
| DrawImage | Draws a bitmap onto the display screen or draws a bitmap onto the surface of another bitmap |
| FillRegion | Fills a region with the color specified in a brush. A region is defined as a set of one or more rectangles joined by Boolean operations |