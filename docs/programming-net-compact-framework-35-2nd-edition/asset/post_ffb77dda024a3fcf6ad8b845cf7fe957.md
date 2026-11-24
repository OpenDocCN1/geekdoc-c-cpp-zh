
because readers must strain their eyes to read the text. Properly spaced text makes readers—and their eyes—happier than poorly spaced text does.

TABLE 11.2: System.Drawing.Graphics Methods for Text Drawing

| Method | Comment |
|---|---|
| DrawString | Draws a single line of text using a specified font and text color |
| MeasureString | Calculates the width and height of a specific character string using a specific font |

### 11.1.3.3 Drawing Support for Raster Output

Table 11.3 summarizes the methods of the Graphics class that draw raster data. We define raster graphics as those functions that operate on an array of pixels. Two of the listed functions copy an icon (DrawIcon) or a bitmap (DrawImage) to a drawing surface. The other two methods fill a rectangular area with the color of an indicated brush. We discuss the details of creating and drawing with bitmaps later in this chapter.

TABLE 11.3: System.Drawing.Graphics Methods for Raster Drawing

| Method | Comment |
|---|---|
| Clear | Accepts a color value and uses that value to fill the entire surface of a window or the entire surface of a bitmap |
| DrawIcon | Draws an icon at a specified location. An icon is a raster image created from two rectangular bitmap masks. The DrawIcon method draws an icon by applying one of the masks to the drawing surface, using a Boolean AND operator, followed by the use of the XOR operator to apply the second mask to the drawing surface. The benefit of icons is that they allow portions of an otherwise rectangular image to display the screen behind the icon. The disadvantage of icons is that they are larger than comparable bitmaps and also slower to draw |
| DrawImage | Draws a bitmap onto the display screen or draws a bitmap onto the surface of another bitmap |
| FillRegion | Fills a region with the color specified in a brush. A region is defined as a set of one or more rectangles joined by Boolean operations |

### 11.1.3.4 Drawing Support for Vector Output

Table 11.4 summarizes the seven methods in the Graphics class that draw vector Graphics objects in the .NET Compact Framework. There are substantially fewer supported vector methods than in the desktop .NET Framework. The vector methods whose names start with Draw draw lines. The vector methods whose names start with Fill fill areas.

TABLE 11.4: System.Drawing.Graphics Methods for Vector Drawing

| Method | Comment |
| :--- | :--- |
| DrawEllipse | Draws the outline of an ellipse using a pen |
| DrawLine | Draws a straight line using a pen |
| DrawPolygon | Draws the outline of a polygon using a pen |
| DrawRectangle | Draws the outline of a rectangle using a pen |
| FillEllipse | Fills the interior of an ellipse using a brush |
| FillPolygon | Fills the interior of a polygon using a brush |
| FillRectangle | Fills the interior of a rectangle using a brush |

## 11.2 Drawing on the Display Screen

The various System.Drawing classes in the .NET Compact Framework exist for two reasons. The first and most important reason is for output to the display screen. The second reason, which exists to support the first reason, is to enable drawing to bitmaps, which can later be displayed on the display screen.

Taken together, the various classes in the System.Drawing namespace support all three families of graphical output: text, raster, and vector. You can draw text onto the display screen using a variety of sizes and styles of fonts. You can draw with raster functions, including functions that draw icons, functions that draw bitmaps, and functions that fill regions or the entire display screen. The third family of graphical functions, vector functions, supports the drawing of lines, polygons, rectangles, and ellipses on the display screen.

9. A region is a set of rectangles. Regions exist primarily to support clipping but can also be used to define an area into which one can draw.

### 11.2.1 Accessing a Graphics Object

For a .NET Compact Framework program to draw on the display screen, it must have an instance of the Graphics class—meaning, of course, a Graphics object. A quick visit to the online documentation in the MSDN Library shows two interesting things about the Graphics class. First, this class provides no public constructors. Second, this class cannot be inherited by other classes. Thus, you might wonder how to access a Graphics object.

Close study of the .NET Compact Framework classes reveals three ways to access a Graphics object: two for a display screen and one for bitmaps. Table 11.5 summarizes three methods that are needed to gain access to a Graphics object. We include a fourth method in the table, Dispose, because you need to call that method to properly dispose of a Graphics object in some circumstances.

The display screen is a shared resource. A multitasking, multithreaded operating system such as Windows CE needs to share the display screen and avoid conflicts between programs. For that reason, Windows CE uses the same mechanism used by Windows on the desktop: Drawing on a display screen is allowed only in a window (i.e., in a form or a control).

To draw on the display screen, a program draws in a control. You get access to a Graphics object for the display screen, then, through controls. Not just any control class can provide this access, however—only the control classes that derive from the Control class can.

TABLE 11.5: .NET Compact Framework Methods for Accessing a Graphics Object

| Namespace | Class | Method | Comment |
| :--- | :--- | :--- | :--- |
| System.Drawing | Graphics | FromImage | Creates a Graphics object for drawing a bitmap. Clean up by calling Dispose |
| System.Drawing | Graphics | Dispose | Reclaims a Graphics object's memory |
| System.Windows.Forms | Control | CreateGraphics | Creates a Graphics object for drawing in a control's client area. Clean up by calling Dispose |
| System.Windows.Forms | Control | Paint event handler | Obtains a Graphics object for a Paint event. Do not call the Dispose method. |

One way to get a Graphics object for the display screen involves the Paint event. The Paint event plays a very important role in the design of the Windows CE user interface, a topic we discuss later in this chapter. Access to a Graphics object is provided to a Paint event handler method as a property of its PaintEventArgs parameter. Incidentally, when you get a Paint event, you are allowed to use the Graphics object while responding to the event. You are not allowed to hold on to a reference to the Graphics object because the .NET Compact Framework needs to recycle the contents of that Graphics object for other controls to use.10

A second way to get a Graphics object is by calling the CreateGraphics method, a method defined in the Control class (and therefore available to classes derived from the Control class). Using the Graphics object returned by this call, your program can draw inside a control's client area. Although the method name suggests that it is creating a Graphics object, this is not what happens. Instead, like the Graphics object that arrives with the Paint event, the Graphics object that is provided by the CreateGraphics method is loaned to you from a supply created and owned by the Windows CE window manager. Therefore, you are required to return this object when you are done by calling the Graphics object's Dispose method. Failure to make this call results in a program hanging.

### Calling the Dispose Method for a Graphics Object

There are two ways to get a Graphics object, but you need to call the Dispose method for only one of those ways. You must call the Dispose method for Graphics objects that are returned by the CreateGraphics method. But you do not call Dispose for Graphics objects that are provided as a parameter to the Paint event handler.

The third way to get a Graphics object is by calling the static FromImage method in the Graphics class. On the desktop, the Image class is an abstract class that serves as the base class for the Bitmap and Metafile classes. Because metafiles are not supported in the .NET Compact

10. Ultimately, the window manager reuses the device context contained within the Graphics object.
