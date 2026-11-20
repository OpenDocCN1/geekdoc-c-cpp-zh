
```java
// Fig. 8.17: MyLine.java
// MyLine class represents a line.
import javafx.scene.canvas.GraphicsContext;
import javafx.scene.paint.Color;

public class MyLine {
   private double x1; // x-coordinate of first endpoint
   private double y1; // y-coordinate of first endpoint
   private double x2; // x-coordinate of second endpoint
   private double y2; // y-coordinate of second endpoint
   private Color strokeColor; // color of this line

   // constructor with input values
   public MyLine( double x1, double y1, double x2, double y2,
      Color strokeColor ) {
      this.x1 = x1;
      this.y1 = y1;
      this.x2 = x2;
      this.y2 = y2;
      this.strokeColor = strokeColor;
   }

   // draw the line in the specified color
   public void draw( GraphicsContext gc ) {
      gc.setStroke( strokeColor );
      gc.strokeLine( x1, y1, x2, y2 );
   }
}
```

Fig. 8.17 | MyLine class represents a line.

## Creating the Draw Random Lines App's GUI

The app's GUI is defined in DrawRandomLines.fxml. We reused the DrawLines.fxml GUI shown in Fig. 4.17, but made the following change to DrawRandomLines.fxml:

- We specified DrawRandomLinesController as the app's Controller class in the Scene Builder Document window's Controller section.

## Class DrawRandomLinesController

Again, we do not show the code for DrawRandomLines.java, because the only changes from earlier examples are the name of the FXML file to load (DrawRandomLines.fxml) and the text displayed in the stage's bar (Draw Random Lines).

In method drawButtonPressed (Fig. 8.18), line 21 creates the MyLine array lines to store 100 lines to draw. Lines 23 and 24 store the Canvas's width and height, which we use in lines 29–32 when choosing random coordinates. Lines 27–40 create a new MyLine for every array element. Lines 29–32 generate random coordinates for each line's endpoints, and lines 35–36 generate a random color. Line 39 creates a new MyLine object with the randomly generated values and stores it in the array. Finally, lines 43–47 clear the Canvas then iterate through the MyLine objects in array lines using an enhanced for statement. Each iteration calls the current MyLine's draw method and passes it the Canvas's GraphicsContext. The MyLine object actually draws itself.

```java
// Fig. 8.18: DrawRandomLinesController.java
// Drawing random lines using MyLine objects.
import java.security.SecureRandom;
import javafx.event.ActionEvent;
import javafx.fxml.FXML;
import javafx.scene.canvas.Canvas;
import javafx.scene.canvas.GraphicsContext;
import javafx.scene.paint.Color;
import javafx.scene.shape.ArcType;

public class DrawRandomLinesController {
   private static final SecureRandom randomNumbers = new SecureRandom();
   @FXML private Canvas canvas;

// draws random lines
@FXML
void drawLinesButtonPressed(ActionEvent event) {
// get the GraphicsContext, which is used to draw on the Canvas
GraphicsContext gc = canvas.getGraphicsContext2D();

MyLine[] lines = new MyLine[100]; // stores the MyLine objects

final int width = (int) canvas.getWidth();
final int height = (int) canvas.getHeight();

// create lines
for (int count = 0; count < lines.length; count++) {
// generate random coordinates
double x1 = randomNumbers.nextInt(width);
double y1 = randomNumbers.nextInt(height);
double x2 = randomNumbers.nextInt(width);
double y2 = randomNumbers.nextInt(height);

// generate a random color
Color color = Color.rgb(randomNumbers.nextInt(256),
randomNumbers.nextInt(256), randomNumbers.nextInt(256));

// add a new MyLine to the array
lines[count] = new MyLine(x1, y1, x2, y2, color);
}

// clear the Canvas then draw the lines
gc.clearRect(0, 0, canvas.getWidth(), canvas.getHeight());

for (MyLine line : lines) {
line.draw(gc);
}
}
}
```

![](img/4280821619cd5e3c795c4b5e26f298e0_416_0.png)

Fig. 8.18 | Drawing random lines using MyLine objects. (Part 2 of 2.)

## GUI and Graphics Case Study Exercise

- 8.1 Enhance the program in Figs. 8.17–8.18 to draw the lines in random thicknesses. You can set the line thickness with GraphicsContext method setLineWidth.

- 8.2 Enhance the program in Figs. 8.17–8.18 to randomly draw rectangles and ovals. Create classes MyRectangle and MyOval. Both classes should include x1, y1, x2, y2 coordinates, a stroke color, a fill color and a boolean flag to determine whether the shape is filled. Declare a constructor in each class with arguments for initializing all the instance variables. To help draw rectangles and ovals, each class should provide methods getUpperLeftX, getUpperLeftY, getWidth and getHeight that calculate the upper-left x-coordinate, upper-left y-coordinate, width and height, respectively, based on the x1, y1, x2, y2 coordinates. The upper-left x-coordinate is the smaller of the two x-coordinate values, the upper-left y-coordinate is the smaller of the two y-coordinate values, the width is the absolute value of the difference between the x-coordinate values, and the height is the absolute value of the difference between the y-coordinate values. (Declaring classes MyRectangle and MyOval as described above will make it easy for you to support drawing with the mouse in Exercise 13.9 after you learn about mouse-event handling in Section 13.3.)

The app’s GUI should provide separate Buttons that draw 100 random MyRectangles and 100 random MyOvals, respectively. Each Button should have a corresponding event handler in the app’s controller.

In addition, modify classes MyLine, MyRectangle and MyOval to include the following capabilities that you’ll use in Section 10.14:

- a) A constructor with no arguments that sets the shape’s coordinates to 0, the stroke color—and for classes MyRectangle and MyOval only—the filled flag to false and the fill color to Color.BLACK.
- b) Set methods for the instance variables in each class. The methods that set a coordinate value should verify that the argument is greater than or equal to zero before setting the coordinate—if it’s not, they should set the coordinate to zero.
- c) Get methods for the instance variables in each class. Method draw should reference the coordinates by the get methods rather than access them directly.

## 8.17 Wrap-Up

In this chapter, we presented additional class concepts. The Time class case study showed a complete class declaration consisting of private data, overloaded public constructors for initialization flexibility, set and get methods for manipulating the class's data, and methods that returned String representations of a Time object in two different formats. You also learned that every class can declare a toString method that returns a String representation of an object of the class and that method toString can be called implicitly whenever an object of a class appears in the code where a String is expected. We showed how to throw an exception to indicate that a problem has occurred.

You learned that this reference is used implicitly in a class's instance methods to access the class's instance variables and other instance methods. You also saw explicit uses of this reference to access the class's members (including shadowed fields) and how to use keyword this in a constructor to call another constructor of the class.

We discussed the differences between default constructors provided by the compiler and no-argument constructors provided by the programmer. You learned that a class can have references to objects of other classes as members—a concept known as composition. You learned more about enum types and how they can be used to create a set of constants for use in a program. You learned about Java's garbage-collection capability and how it (unpredictably) reclaims the memory of objects that are no longer used. The chapter explained the motivation for static fields in a class and demonstrated how to declare and use static fields and methods in your own classes. You also learned how to declare and initialize final variables.

You learned that fields declared without an access modifier are given package access by default. You saw the relationship between classes in the same package that allows each class in a package to access the package-access members of other classes in the package. Finally, we demonstrated how to use class BigDecimal to perform precise monetary calculations.

In the next chapter, you'll learn about an important aspect of object-oriented programming in Java—inheritance. You'll see that all classes in Java are related by inheritance, directly or indirectly, to the class called Object. You'll also begin to understand how the relationships between classes enable you to build more powerful apps.

## Summary

### Section 8.2 Time Class Case Study

- The public methods of a class are also known as the class's public services or public interface (p. 382). They present to the class's clients a view of the services the class provides.

- A class's private members are not accessible to its clients.

- String class static method format (p. 384) is similar to method System.out.printf except that format returns a formatted String rather than displaying it in a command window.

- All objects in Java have a toString method that returns a String representation of the object. Method toString is called implicitly when an object appears in code where a String is needed.

### Section 8.3 Controlling Access to Members

- The access modifiers public and private control access to a class's variables and methods.
