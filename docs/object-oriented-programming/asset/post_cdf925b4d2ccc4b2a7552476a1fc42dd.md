

```
height="250">
</applet>
/*
public class drawArc extends Applet
{
    public void paint(Graphics g)
    {
        g.drawArc(200, 80, 80, 80, 0, 180);
    }
}
```

In Listing 6, the object of Graphics class (g) invokes the drawArc() method that draws an arc starting at coordinate 200,80 and ended at coordinate 80,80. The starting and ending angles of this arc is 0 degree and 180 degree. Figure 21 shows the output of Listing 6:

![](img/f9857ae7ef08568f471b41c07cb64954_363_0.png)

### Figure 21: Drawing an Arc Using drawArc() Method

## Drawing Polygon

The drawPolygon() method of the Graphics class is used to draw an arbitrary shape. It is used to draw a polygon with n sides, where n is number of sides of a polygon. The syntax to use the drawPolygon() method is as follows:

```
void drawPolygon(int xPoints[], int yPoints[], int numPoints)
```

Here, the drawPolygon() method draws a polygon whose starting and ending positions are specified by the pairs of co-ordinates contained within the xPoints and yPoints arrays. The number of elements defined in the xPoints or yPoints arrays is equal to the value of the numPoints variable. Listing 7 shows the use of the drawPolygon() method in the DrawPolygon.java file (you can find the DrawPolygon.java file on the CD in the code\Appendix A folder).

### Listing 7: The DrawPolygon.java File

```
import java.awt.*;
import java.applet.*;
/*
<applet code="DrawPolygon.class"
width=250
height="250">
</applet>
*/
public class DrawPolygon extends Applet
{
public void paint(Graphics g)
{
int xpoints[] = {25, 75, 125, 85, 125, 75, 25, 65};
int ypoints[] = {50, 90, 50, 100, 150, 110, 150, 100};
int num = 8;
g.drawPolygon(xpoints, ypoints, num);
}
}
```

In Listing 7, the DrawPolygon applet invokes the drawPolygon() method that draws a polygon of 8 sides. Figure 22 shows a polygon shape drawn on an applet:

![](img/f9857ae7ef08568f471b41c07cb64954_364_0.png)

### Figure 22: Drawing a Polygon Using drawPolygon() Method

Now, you know how to draw rectangle, oval and other shapes. Let's see how to fill color in these shapes.

## A.7 Working with the Color Class

The java.awt.Color class is used to create new color, or use some predefined color constants, such as red, green in an applet or a standalone application. Java allows us to create up to 24 million different colors. Table 24 lists the fields of the Color class:

| static Color black | static Color blue | static Color cyan |
| :--- | :--- | :--- |
| static Color darkGray | static Color gray | static Color green |
| static Color lightGray | static Color magenta | static Color orange |
| static Color pink | static Color red | static Color white |
| static Color yellow | | |

The fields provided in Table 24 are used to set a color or get the current color of an applet. Table 25 lists the constructors of the Color class:

| Constructor | Description |
| :--- | :--- |
| Color(ColorSpace cspace, float[] components, float alpha) | Creates a color in the color space of the supplied ColorSpace class. |
| Color(float r, float g, float b) | Creates an opaque color with the given red, green, and blue values in the range 0.0 to 1.0. |
| Color(float r, float g, float b, float a) | Creates a color with the given red, green, blue, and alpha values in the range 0.0 to 1.0. |
| Color(int rgb) | Creates an opaque color with the given combined RGB value, consisting of the red value in bits 16 to 23, the green value in bits 8 to 15, and the blue value in bits 0 to 7. |
| Color(int rgba, boolean hasalpha) | Creates a color with the given combined RGB value, consisting of the alpha value in bits 24 to 31, the red value in bits 16 to 23, the green value in bits 8 to 15, and the blue value in bits 0 to 7. |
| Color(int r, int g, int b) | Creates an opaque color with the given red, green, and blue values in the range 0 to 255. |
| Color(int r, int g, int b, int a) | Creates a color with the given red, green, blue, and alpha values in the range 0 to 255. |

Table 26 lists the methods of the Color class:

| Method Does | Description |
| :--- | :--- |
| Color brighter() | Makes a brighter version of a color. |
| PaintContext createContext(ColorModel cm, Rectangle r, Rectangle2D r2d, AffineTransform xform, RenderingHints hints) | Creates and returns a paint context to generate a pattern in solid color. |
| Color darker() | Makes a darker version of a color. |
| static Color decode(String nm) | Converts a string into an integer and returns the specified color. |
| boolean equals(Object obj) | Determines whether another color is equal to a specified color. |
| int getAlpha() | Gets a alpha value in the range of 0-255. |
| int getBlue() | Gets a blue value. |
| static Color getColor(String nm) | Finds a color in the system properties specified with the nm string. |
| static Color getColor(String nm, Color v) | Finds a color in the system properties specified with the nm string, and a color specified with the v field. |
| static Color getColor | Finds a color in the system properties. |
| float[] getColorComponents (ColorSpace cspace, float[] comparray) | Gets a float array containing the color components of the Color object in the ColorSpace class. |
| float[] getColorComponents (float[] comparray) | Gets a float array containing only the color components of the Color class. |
| ColorSpace getColorSpace() | Gets the color space of the Color object. |
| float[] getComponents (ColorSpace cspace, float[] comparray) | Gets a float array containing the color and alpha components of the Color class specified with an object of the ColorSpace class. |
| float[] getComponents (float[] comparray) | Gets a float array containing a color and alpha components of the Color object. |
| int getGreen() | Gets the green value in the range of 0-255. |
| static Color getHSBColor(float h, float s, float b) | Creates a Color object based on HSB (hue, saturation, and brightness) values. |
| int getRed() | Gets the red value in the range of 0-255. |
| int getRGB() | Gets the RGB value representing a color in the default color model. |
| float[] getRGBColorComponents (float[] comparray) | Gets a float array containing only the color components of the Color class. |
| float[] getRGBComponents (float[] comparray) | Gets a float array containing color components and alpha components of the Color class. |
| int getTransparency() | Returns the transparency mode for a color. |
| int hashCode() | Computes the hashcode for a color. |
| static int HSBtoRGB(float hue, float saturation, float brightness) | Converts the components of a color given by a HSB model into the default RGB model. |
| static float[] RGBtoHSB(int r, int g, int b, float[] hsbvals) | Converts the components of a color, as given by the RGB model into an equivalent set of values for the HSB model. |
| String toString() | Gets a string representation of a color. |

To create a new color, you need to pass the field (red, green, blue) of the Color class as parameters of the Color's constructor. The following snippet shows how to create color:

```
Color c = new Color(red, green, blue);
```

Now, you are free to set this new color as the drawing color using setForeground() method as shown in the following code snippet:

```
setForeground(c);
```

Now, drawing operations takes place in the color (c) we have specified. You can also use a predefined color, such as Color.blue, as in this case, where you are setting the background color. The following code snippet shows how to use the predefined color:

```
setBackground(Color.blue);
```

In fact, you can also fill color in figures using the Graphics methods, such as fillArc(), and fillOval(). Listing 8 shows the ColorShow.java file that explains how to use colors in an applet (you can find the ColorShow.java file on the CD in the code\Appendix A folder):

### Listing 8: The ColorShow.java File

```
import java.awt.*;
import java.applet.*;
/*
<applet code = "ColorShow" width=300 height=200>
</applet>
*/
public class ColorShow extends Applet
{
    public void paint(Graphics g)
    {
        g.setColor(Color.red);
        g.drawOval(10, 10, 50, 50);
        g.fillOval(70, 90, 140, 100);
        g.setColor(Color.blue);
        g.drawRect(10, 10, 100, 50);
        g.drawRect(10, 10, 50, 50);
        g.setColor(Color.cyan);
        g.fillRect(100, 60, 50, 50);
        g.drawRoundRect(190, 10, 60, 50, 15, 15);
        g.setColor(Color.green);
        g.fillOval(20, 150, 190, 160, 60);
        g.fillArc(230, 15, 150, 200, 150, 75);
    }
}
```

In Listing 8, the ColorShow applet invokes the setColor() method to set various colors for different shapes such as oval, rectangle, arc, and circle. Figure 23 shows various shapes with different colors:

![](img/f9857ae7ef08568f471b41c07cb64954_367_0.png)

### Figure 23: Filling Objects with Color

Now, you know how to use colors in graphics. With this, you come to the end of this appendix.

