
The following recursive method implements this algorithm:

```
public static void decToBin(int num, int base)
{
    if (num == 0)
        System.out.print(0);
    else if (num > 0)
    {
        decToBin(num / base, base);
        System.out.print(num % base);
    }
}
```

Figure 13-8 traces the execution of the following statement:

decToBin(13, 2);

where num is 13 and base is 2.

![](img/385f0ac1812333f7bf8ea10e955cbe13_927_0.png)

### FIGURE 13-8 Execution of decToBin(13, 2)

Because the if statement in Call 5 succeeds, this call prints 0. The second output is produced by Call 4, which prints 1; the third output is produced by Call 3, which prints 1; the fourth output is produced by Call 2, which prints 0; and the fifth output is produced by Call 1, which prints 1. Thus, the output of the statement:

```
decToBin(13, 2);
```

is:

01101

The following Java program tests the method decToBin:

```
//////////////////////////////////////////
// Author: D.S. Malik
//
// Recursion: Program - Decimal to Binary
// This program uses recursion to find the
// binary representation of a nonnegative integer.
//////////////////////////////////////////
import java.util.*;
public class DecimalToBinary
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
      int decimalNum;
      int base;
      base = 2;
      System.out.print("Enter a nonnegative integer in "
         + "decimal: ");
      decimalNum = console.nextInt();
      System.out.println();
      System.out.print("Decimal " + decimalNum + " = ");
      decToBin(decimalNum, base);
      System.out.println(" binary");
   }
   public static void decToBin(int num, int base)
   {
      if (num == 0)
         System.out.print(0);
      else if (num > 0)
      {
         decToBin(num / base, base);
         System.out.print(num % base);
      }
   }
}
```

Sample Run: (In this sample run, the user input is shaded.)
Enter a nonnegative integer in decimal: 57
Decimal 57 = 0111001 binary

## PROGRAMMING EXAMPLE: Sierpinski Gasket

To draw the shapes of natural scenes, such as mountains, trees, and clouds, graphic programmers typically use special mathematical tools, called **fractals**, related to fractal geometry. Fractal geometry is a major area of research in mathematics in its own right. The term fractal was introduced by the mathematician Benoit Mandelbrot in the mid-1970s. Mandelbrot is credited with the development of systematic fractal geometry, which provides a description of many seemingly complex forms found in nature. One kind of fractal, called a self-similar fractal, is a geometric shape in which certain patterns repeat, sometimes at different scales and with different orientations. Mandelbrot is recognized as the first person to demonstrate that fractals occur in various places in mathematics and nature.

Because certain patterns occur at various places in a fractal, a convenient and effective way to write programs to draw fractals is to use recursion. This section describes a special type of fractal called a **Sierpinski gasket**.

Suppose that you have the triangle ABC as given in Figure 13-9(a). Now determine the midpoints P, Q, and R of the sides AB, AC, and BC, respectively. Next, draw the lines PQ, QR, and PR. This creates three triangles, APQ, BPR, and CRQ, as shown in Figure 13-9(b), which have similar sizes as the triangle ABC. The process of finding the midpoints of the sides and then drawing lines through those midpoints is now repeated on each of the triangles APQ, BPR, and CRQ, as shown in Figure 13-9(c). Figure 13-9(a) is called a Sierpinski gasket of order (or level) 0, Figure 13-9(b) is called a Sierpinski gasket of order (or level) 1, Figure 13-9(c) is called a Sierpinski gasket of order (or level) 2, and Figure 13-9(d) shows a Sierpinski gasket of order (or level) 3.

![](img/385f0ac1812333f7bf8ea10e955cbe13_930_0.png)

### FIGURE 13-9 Sierpinski gaskets of various orders (levels)

**Input:** A nonnegative integer indicating the level of the Sierpinski gasket.

**Output:** A triangle shape displaying a Sierpinski gasket of the given order.

The problem is as described previously. Initially, we specify the coordinates of the first triangle and then draw the triangle. We use the class Point to store the x-y coordinates of a point. (The class Point is a predefined Java class and is contained in the package java.awt.) We also use the method drawLine, as described in Chapter 12, to draw a line between two points.

For each triangle, we need three objects of the class Point to store the vertices of the triangle, and three more objects to store the midpoints of each side. Because we frequently need to find the midpoints of a line, we write the method midPoint, which returns the coordinates of the midpoint of a line. Its definition is:

```
private Point midPoint(Point pOne, Point pTwo)
{
    Point mid = new Point( (pOne.x + pTwo.x) / 2,
                           (pOne.y + pTwo.y) / 2 );

    return mid;
}
```

The recursive algorithm to draw a Sierpinski gasket is as follows:
**Base case:** If the level is 0, draw the first triangle.
**Recursive case:** If the level is greater than 0, then for each triangle in the Sierpinski gasket, find the midpoints of the sides and draw lines through those points.
Suppose that p1, p2, and p3 are the three vertices of a triangle, and lev denotes the number of levels of the Sierpinski gasket to be drawn. The following method implements the recursive algorithm to draw a Sierpinski gasket:

```
private void drawSierpinski(Graphics g, int lev,
                            Point p1, Point p2, Point p3)
{
    Point midP1P2;
    Point midP2P3;
    Point midP3P1;

    if (lev > 0)
    {
        g.drawLine(p1.x, p1.y, p2.x, p2.y);
        g.drawLine(p2.x, p2.y, p3.x, p3.y);
        g.drawLine(p3.x, p3.y, p1.x, p1.y);

        midP1P2 = midPoint(p1, p2);
        midP2P3 = midPoint(p2, p3);
        midP3P1 = midPoint(p3, p1);

        drawSierpinski(g, lev - 1, p1, midP1P2, midP3P1);
        drawSierpinski(g, lev - 1, p2, midP2P3, midP1P2);
        drawSierpinski(g, lev - 1, p3, midP3P1, midP2P3);
    }
}
```

The following program listing provides the complete algorithm to draw a Sierpinski gasket of a given order. Notice that the program uses an input dialog box to get the user's input.

## COMPLETE PROGRAM LISTING

```
//****************************************************************
// Author: D.S. Malik
// Program: Drawing a Sierpinski Gasket
// Given the order of a Sierpinski Gasket, this program
// draws a Sierpinski Gasket of that order.
//****************************************************************

import java.awt.*;
import javax.swing.*;

public class SierpinskiGasket extends JApplet
{
   int level = 0;

   public void init()
   {
      String levelStr = JOptionPane.showInputDialog
                         ("Enter the recursion depth: ");

      level = Integer.parseInt(levelStr);
   }

   public void paint(Graphics g)
   {
      Point pointOne = new Point(60, 160);
      Point pointTwo = new Point(220, 160);
      Point pointThree = new Point(140, 20);

      drawSierpinski (g, level, pointOne, pointTwo,
                      pointThree);
   }

   private void drawSierpinski (Graphics g, int lev,
                                Point p1, Point p2, Point p3)
   {
      Point midP1P2;
      Point midP2P3;
      Point midP3P1;

      if (lev > 0)
      {
         g.drawLine(p1.x, p1.y, p2.x, p2.y);
         g.drawLine(p2.x, p2.y, p3.x, p3.y);
         g.drawLine(p3.x, p3.y, p1.x, p1.y);

         midP1P2 = midPoint (p1, p2);
         midP2P3 = midPoint (p2, p3);
         midP3P1 = midPoint (p3, p1);

         drawSierpinski(g, lev - 1, p1, midP1P2, midP3P1);
         drawSierpinski(g, lev - 1, p2, midP2P3, midP1P2);
         drawSierpinski(g, lev - 1, p3, midP3P1, midP2P3);
      }
   }
   private Point midPoint(Point pOne, Point pTwo)
   {
       Point mid = new Point( (pOne.x + pTwo.x) / 2,
               (pOne.y + pTwo.y) / 2 );
       return mid;
   }
}
```

Sample Run: Figure 13-10 shows a sample run. In this sample run, the user input is entered in the input dialog box.

![](img/385f0ac1812333f7bf8ea10e955cbe13_933_0.png)

### FIGURE 13-10 Recursion depth of 4 produces a Sierpinski gasket of order 3

## QUICK REVIEW

- 1. The process of solving a problem by reducing it to smaller versions of itself is called recursion.
- 2. A recursive definition defines the problem in terms of smaller versions of itself.
- 3. Every recursive definition has one or more base cases.
