
## LISTING 9.15

```
// ********************************************************
// Rebound.java       Author: Lewis/Loftus
// Demonstrates an animation and the use of the Timer class.
// ********************************************************

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class Rebound
{
  //-----------------------------------------------------------------
  //  Displays the main frame of the program.
  //-----------------------------------------------------------------
  public static void main (String[] args)
  {
    JFrame frame = new JFrame ("Rebound");
    frame.setDefaultCloseOperation (JFrame.EXIT_ON_CLOSE);

    frame.getContentPane().add(new ReboundPanel());
    frame.pack();
    frame.setVisible(true);
  }
}
```

## DISPLAY

![](img/1efaab5d34a978460f04ec9facb45c1a_500_0.png)

## LISTING 9.16

```java
//********************************************************************
//  ReboundPanel.java       Author: Lewis/Loftus
//  Represents the primary panel for the Rebound program.
//********************************************************************

import java.awt.*;
import java.awt.event.*;
import javax.swing.*;

public class ReboundPanel extends JPanel
{
   private final int WIDTH = 300, HEIGHT = 100;
   private final int DELAY = 20, IMAGE_SIZE = 35;

   private ImageIcon image;
   private Timer timer;
   private int x, y, moveX, moveY;

   //-----------------------------------------------------------------
   //  Sets up the panel, including the timer for the animation.
   //-----------------------------------------------------------------
   public ReboundPanel()
   {
      timer = new Timer(DELAY, new ReboundListener());

      image = new ImageIcon ("happyFace.gif");

      x = 0;
      y = 40;
      moveX = moveY = 3;

      setPreferredSize (new Dimension(WIDTH, HEIGHT));
      setBackground (Color.black);
      timer.start();
   }

   //-----------------------------------------------------------------
   //  Draws the image in the current location.
   //-----------------------------------------------------------------
   public void paintComponent (Graphics page)
   {
      super.paintComponent (page);
      image.paintIcon (this, page, x, y);
   }
}
```

## LISTING 9.16 continued

```
//****************************************************************
//  Represents the action listener for the timer.
//****************************************************************
private class ReboundListener implements ActionListener
{
   //  Updates the position of the image and possibly the direction
   //  of movement whenever the timer fires an action event.
   public void actionPerformed (ActionEvent event)
   {
      x += moveX;
      y += moveY;

      if (x <= 0 || x >= WIDTH-IMAGE_SIZE)
         moveX = moveX * -1;

      if (y <= 0 || y >= HEIGHT-IMAGE_SIZE)
         moveY = moveY * -1;

      repaint();
   }
}
```

The actionPerformed method of the listener updates the current x and y coordinate values, then checks to see if those values cause the image to “run into” the edge of the panel. If so, the movement is adjusted so that the image will make future moves in the opposite direction horizontally, vertically, or both. Note that this calculation takes the image size into account.

The speed of the animation in this program is a function of two factors: the pause between the action events and the distance the image is shifted each time. In this example, the timer is set to generate an action event every 20 milliseconds, and the image is shifted 3 pixels each time it is updated. You can experiment with these values to change the speed of the animation. The goal should be to create the illusion of movement that is pleasing to the eye.

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

### SR 9.28 What does a Timer object do?

### SR 9.29 List each of the Timer methods used in the Rebound program, and describe how they are used.

### SR 9.30 Describe how you would change the ReboundPanel class to provide each of the following changes to the Rebound program:
- a. The smiling face moves faster.
- b. The smiling face moves slower.
- c. A different image bounces around.
- d. Larger “jumps” are made by the smiling face.
- e. Each time the smiling face “hits” a window edge it speeds up.

## Summary of Key Concepts

- Inheritance is the process of deriving a new class from an existing one.
- One purpose of inheritance is to reuse existing software.
- Inheritance creates an is-a relationship between the parent and child classes.
- Protected visibility provides the best possible encapsulation that permits inheritance.
- A parent's constructor can be invoked using the super reference.
- A child class can override (redefine) the parent's definition of an inherited method.
- The child of one class can be the parent of one or more other classes, creating a class hierarchy.
- Common features should be located as high in a class hierarchy as is reasonably possible.
- All Java classes are derived, directly or indirectly, from the Object class.
- The toString and equals methods are inherited by every class in every Java program.
- An abstract class cannot be instantiated. It represents a concept on which other classes can build their definitions.
- A class derived from an abstract parent must override all of its parent's abstract methods, or the derived class will also be considered abstract.
- Inheritance can be applied to interfaces so that one interface can be derived from another.
- Private members are inherited by the child class, but cannot be referenced directly by name. They may be used indirectly, however.
- Software design must carefully and specifically address inheritance.
- The final modifier can be used to restrict inheritance.
- The classes that represent Java GUI components are organized into a class hierarchy.
- A listener class can be created by deriving it from an event adapter class.
- A Timer object generates action events at regular intervals and can be used to control an animation.

## Exercises

Visit www.myprogramminglab.com to complete many of these Exercises online and get instant feedback.

![](img/1efaab5d34a978460f04ec9facb45c1a_505_0.png)

### EX 9.1 Draw a UML class diagram showing an inheritance hierarchy containing classes that represent different types of clocks. Show the variables and method names for two of these classes.

### EX 9.2 Show an alternative diagram for the hierarchy in Exercise 9.1. Explain why it may be a better or worse approach than the original.

### EX 9.3 Draw a UML class diagram showing an inheritance hierarchy containing classes that represent different types of cars, organized first by manufacturer. Show some appropriate variables and method names for at least two of these classes.

### EX 9.4 Show an alternative diagram for the hierarchy in Exercise 9.3 in which the cars are organized first by type (sports car, sedan, SUV, etc.). Show some appropriate variables and method names for at least two of these classes. Compare and contrast the two approaches.

### EX 9.5 Draw a UML class diagram showing an inheritance hierarchy containing classes that represent different types of airplanes. Show some appropriate variables and method names for at least two of these classes.

### EX 9.6 Draw a UML class diagram showing an inheritance hierarchy containing classes that represent different types of trees (oak, elm, etc.). Show some appropriate variables and method names for at least two of these classes.

### EX 9.7 Draw a UML class diagram showing an inheritance hierarchy containing classes that represent different types of payment transactions at a store (cash, credit card, etc.). Show some appropriate variables and method names for at least two of these classes.

### EX 9.8 Experiment with a simple derivation relationship between two classes. Put println statements in constructors of both the parent and child classes. Do not explicitly call the constructor of the parent in the child. What happens? Why? Change the child's constructor to explicitly call the constructor of the parent. Now what happens?
