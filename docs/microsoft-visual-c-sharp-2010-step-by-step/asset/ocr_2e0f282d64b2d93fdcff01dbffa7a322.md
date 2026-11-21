+   12. Add the following using statements to the list at the top of the Circle.cs file:
+   
+   using System.Windows;
+   using System.Windows.Media;
+   using System.Windows.Shapes;
+   using System.Windows.Controls;

+   13. Modify the definition of the Circle class so that it implements the IDraw and IColor interfaces as shown here in bold:
+   
+   class Circle : IDraw, IColor
+   {
+   }

+   14. Add the following private variables shown in bold to the Circle class. These variables will hold the position and size of the Circle object on the canvas. The Ellipse class is another WPF class that you will use to draw the circle.
+   
+   class Circle : IDraw, IColor
+   {
+       private int radius;
+       private int locX = 0, locY = 0;
+       private Ellipse circle = null;
+   }

+   15. Add the constructor shown in bold to the Circle class. This constructor initializes the radius field.
+   
+   class Circle : IDraw, IColor
+   {
+       ...
+       public Circle(int radius)
+       {
+           this.radius = radius;
+       }
+   }

+   16. Add the SetLocation method shown below to the Circle class. This method implements part of the IDraw interface, and the code is exactly the same as that in the Square class.
+   
+   void IDraw.SetLocation(int xCoord, int yCoord)
+   {
+       this.locX = xCoord;
+       this.locY = yCoord;
+   }