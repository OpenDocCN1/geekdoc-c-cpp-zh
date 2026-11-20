
![](img/1efaab5d34a978460f04ec9facb45c1a_117_0.png)

FIGURE 2.8 A digitized picture with a small portion magnified

A traditional two-dimensional Cartesian coordinate system has two axes that meet at the origin. Values on either axis can be negative or positive. The Java programming language has a relatively simple coordinate system in which all of the visible coordinates are positive. Figure 2.9 compares a traditional coordinate system to the Java coordinate system.

Each point in the Java coordinate system is represented using an (x, y) pair of values. The top-left corner of any Java drawing area has coordinates (0, 0). The x-axis coordinates get larger as you move to the right, and the y-axis coordinates get larger as you move down.

> **KEY CONCEPT**
> Java's coordinate system has the origin in the upper-left corner and all visible coordinates are positive.

![](img/1efaab5d34a978460f04ec9facb45c1a_117_1.png)

FIGURE 2.9 A traditional coordinate system and the Java coordinate system

As we've seen in previous examples, a Java program does not have to be graphical in nature. However, if it is, each graphical component in the program has its own coordinate system, with the origin (0, 0) in the top-left corner. This consistent approach makes it relatively easy to manage various graphical elements.

## Representing Color

Color pictures are divided into pixels, just as black and white pictures are. However, because each pixel can be one of many possible colors, it is not sufficient to represent each pixel using only one bit. There are various ways to represent the color of a pixel. Let's briefly discuss one popular technique.

> **KEY CONCEPT**
> Colors are represented in Java using an RGB value—three values that represent the contributions of the primary colors red, green, and blue.

Every color can be represented as a mix of three primary colors: red, green, and blue. In Java, as in many other computer languages, colors are specified by three numbers that are collectively referred to as an RGB value. RGB stands for Red-Green-Blue. Each number represents the contribution of a primary color. Using one byte (eight bits) to store each of the three numbers, the numbers can range from 0 to 255. The level of each primary color determines the overall color. For example, high values of red and green combined with a low level of blue results in a shade of yellow.

| Color | Object | RGB Value |
|---|---|---|
| black | Color.black | 0, 0, 0 |
| blue | Color.blue | 0, 0, 255 |
| cyan | Color.cyan | 0, 255, 255 |
| gray | Color.gray | 128, 128, 128 |
| dark gray | Color.darkGray | 64, 64, 64 |
| light gray | Color.lightGray | 192, 192, 192 |
| green | Color.green | 0, 255, 0 |
| magenta | Color.magenta | 255, 0, 255 |
| orange | Color.orange | 255, 200, 0 |
| pink | Color.pink | 255, 175, 175 |
| red | Color.red | 255, 0, 0 |
| white | Color.white | 255, 255, 255 |
| yellow | Color.yellow | 255, 255, 0 |

In Java, a programmer uses the Color class, which is part of the java.awt package, to define and manage colors. Each object of the Color class represents a single color. The class contains several instances of itself to provide a basic set of predefined colors. Figure 2.10 lists the predefined colors of the Color class. It also contains methods to define and manage many other colors.

> **KEY CONCEPT**
> The Color class contains several predefined colors that are commonly used, and can be used to define many others.

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 2.38 How can a black and white picture be represented using 1s and 0s?
- SR 2.39 Three corners of a rectangle drawn using the Java coordinate system have coordinates (3, 4), (3, 7), and (8, 7). What are the coordinates of the fourth corner?
- SR 2.40 Two corners of a square drawn using the Java coordinate system have coordinates (5, 10) and (8, 10). What are the coordinates of the other two corners?
- SR 2.41 How many bits are needed to store a color picture that is 300 pixels wide and 200 pixels high? Assume color is represented using the RGB technique described in this chapter and that no special compression technique is used.

## 2.8 Applets

There are two kinds of Java programs: Java applets and Java applications. A Java applet is a Java program that is intended to be embedded into an HTML document, transported across a network, and executed using a Web browser. A Java application is a stand-alone program that can be executed using a Java interpreter. All programs presented thus far in this book have been Java applications.

> **KEY CONCEPT**
> Applets are Java programs that are usually transported across a network and executed using a Web browser.

The Web enables users to send and receive various types of media, such as text, graphics, and sound, using a point-and-click interface that is extremely convenient and easy to use. A Java applet was the first kind of executable program that could be retrieved using Web software. Java applets are considered just another type of media that can be exchanged across the Web.

Though Java applets are generally intended to be transported across a network, they don't have to be. They can be viewed locally using a Web browser. For that matter, they don't even have to be executed through a Web browser at all. A tool in Sun's Java Software Development Kit called appletviewer can be used to interpret and execute an applet. We use appletviewer to display applets in this book. However, usually the point of making a Java applet is to provide a link to it on a Web page and allow it to be retrieved and executed by Web users anywhere in the world.

Java bytecode (not Java source code) is linked to an HTML document and sent across the Web. A version of the Java interpreter embedded in a Web browser is used to execute the applet once it reaches its destination. A Java applet must be compiled into bytecode format before it can be used with the Web.

There are some important differences between the structure of a Java applet and the structure of a Java application. Because the Web browser that executes an applet is already running, applets can be thought of as a part of a larger program. As such they do not have a main method where execution starts. The paint method in an applet is automatically invoked by the applet. Consider the program in Listing 2.10, in which the paint method is used to draw a few shapes and write a quotation by Albert Einstein to the screen.

The two import statements at the beginning of the program explicitly indicate the packages that are used in the program. In this example, we need the JApplet

## LISTING 2.10

```java
//********************************************************
// Einstein.java       Author: Lewis/Loftus
//
// Demonstrates a basic applet.
//********************************************************

import javax.swing.JApplet;
import java.awt.*;

public class Einstein extends JApplet
{
   // Draws a quotation by Albert Einstein among some shapes.
   //---------------------------------------------------------

   public void paint (Graphics page)
   {
      page.drawRect (50, 40, 40, 40); // square
      page.drawRect (60, 80, 225, 30); // rectangle
      page.drawOval (75, 65, 20, 20); // circle
      page.drawLine (35, 60, 100, 120); // line

      page.drawString ("Out of clutter, find simplicity.", 110, 70);
      page.drawString ("-- Albert Einstein", 130, 100);
   }
}
```

## LISTING 2.10 continued DISPLAY

![](img/1efaab5d34a978460f04ec9facb45c1a_121_0.png)

class, which is part of the javax.swing package, and various graphics capabilities defined in the java.awt package. Chapter 3 explores import statements further.

A class that defines an applet extends the JApplet class, as indicated in the header line of the class declaration. This process is making use of the object-oriented concept of inheritance, which we discussed in Chapter 1 and explore in more detail later in the book. Applet classes must also be declared as public.

The paint method is one of several applet methods that have particular significance. It is invoked automatically whenever the graphic elements of the applet need to be painted to the screen, such as when the applet is first run or when another window that was covering it is moved.

Note that the paint method accepts a Graphics object as a parameter. A Graphics object defines a particular graphics context with which we can interact. The graphics context passed into an applet's paint method represents the entire applet window. Each graphics context has its own coordinate system. In later examples, we will have multiple components, each with its own graphics context.

A Graphics object allows us to draw various shapes using methods such as drawRect, drawOval, drawLine, and drawString. The parameters passed to the drawing methods specify the coordinates and sizes of the shapes to be drawn. We explore these and other methods that draw shapes in the next section.
