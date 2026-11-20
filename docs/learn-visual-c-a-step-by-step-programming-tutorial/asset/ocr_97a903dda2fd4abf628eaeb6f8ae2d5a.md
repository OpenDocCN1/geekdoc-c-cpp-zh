by y (increases from 0 to the bottom).

The process for each page is to decide “what goes where” and then position the desired information using the appropriate graphics method. Any of the graphics methods we have learned can be used to put information on the graphic object. Here, we limit the discussion to printing text, lines, rectangles and images.

To place text on the graphics object (e.Graphics), use the DrawString method introduced in Chapter 9. To place the string myString at position (x, y), using the font object myFont and brush object myBrush, the syntax is: e.Graphics.DrawString(myString, myFont, myBrush, x, y); With this statement, you can place any text, anywhere you like, with any font, any color and any brush style. You just need to make the desired specifications. Each line of text on a printed page will require a DrawString statement.

Also in Chapter 9, we discussed methods for determining the size of strings. This is helpful for both vertical and horizontal placement of text on a page. To determine the height (in pixels) of a particular font, use: myFont.GetHeight();

If you need width and height of a string use:

```
e.Graphics.MeasureString(myString, myFont);
```

This method returns a SizeF structure with two properties: Width and Height (both in 1/100th of an inch). These two properties are useful for justifying (left, right, center, vertical) text strings.

Many times, you use lines in a document to delineate various sections. To draw a line on the graphics object, use the DrawLine method (from Chapter 8): e.Graphics.DrawLine(myPen, x1, y1, x2, y2);

This statement will draw a line from (x1, y1) to (x2, y2) using the pen object myPen.

To draw a rectangle (used with tables or graphics regions), use the DrawRectangle method (from Chapter 8): e.Graphics.DrawRectangle(myPen, x1, y1, x2, y2);

This statement will draw a rectangle with upper left corner at (x1, y1) and lower right corner at (x2, y2) using the pen object myPen.

Finally, the DrawImage method (from Chapter 9) is used to position an image (myImage) object on a page. The syntax is: e.Graphics.DrawImage(myImage, x, y, width, height); The upper left corner of myImage will be at (x, y) with the specified width and height. Any image will be scaled to fit the specified region.

If DrawImage is to be used to print the contents of a panel control hosting a graphics object, you must ensure the graphics are persistent as discussed in Chapter 9. We review those steps. For a panel named pnlExample, establish the BackgroundImage as an empty bitmap: pnlExample.BackgroundImage = new Bitmap(pnlExample.ClientSize.Width, pnlExample.ClientSize.Height, Imaging.PixelFormat.Format24bppRgb); Then, establish the