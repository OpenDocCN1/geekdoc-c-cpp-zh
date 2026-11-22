```
/*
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

![](bbox=[0.33, 0.33, 0.73, 0.52])

# Figure 22: Drawing a Polygon Using drawPolygon() Method

Now, you know how to draw rectangle, oval and other shapes. Let's see how to fill color in these shapes.

# A.7 Working with the Color Class

The java.awt.Color class is used to create new color, or use some predefined color constants, such as red, green in an applet or a standalone application. Java allows us to create up to 24 million different colors. Table 24 lists the fields of the Color class :

| static Color black | static Color blue | static Color cyan |
| :--- | :--- | :--- |
| static Color darkGray | static Color gray | static Color green |
| static Color lightGray | static Color magenta | static Color orange |
| static Color pink | static Color red | static Color white |
| static Color yellow | | |

The fields provided in Table 24 are used to set a color or get the current color of an applet. Table 25 lists the constructors of the Color class: