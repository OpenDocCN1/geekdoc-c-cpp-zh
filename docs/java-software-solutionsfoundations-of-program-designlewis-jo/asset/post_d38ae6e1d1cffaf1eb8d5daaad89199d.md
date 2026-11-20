
- PP 3.6 Write an application that reads the lengths of the sides of a triangle from the user. Compute the area of the triangle using Heron's formula (below), in which s represents half of the perimeter of the triangle and a, b, and c represent the lengths of the three sides. Print the area to three decimal places.

  Area = √(s(s-a)(s-b)(s-c))

- PP 3.7 Write an application that generates a random integer in the range 20 to 40, inclusive, and displays the sine, cosine, and tangent of that number.

- PP 3.8 Write an application that generates a random integer radius (r) and height (h) for a cylinder in the range 1 to 10, inclusive, and then computes the volume and surface area of the cylinder.

  Volume = πr²h

  Area = 2πrh

- PP 3.9 Write an application that displays a frame containing two labels that display your name, one for your first name and one for your last name. Experiment with the size of the window to see the labels change their orientation to each other.

- PP 3.10 Write an application that displays a frame containing two panels. Each panel should contain two images (use four unique images—your choice). Fix the size of the first panel so that both of its images remain side by side. Allow the other panel to change size as needed. Experiment with the size of the window to see the images change orientation. Make sure you understand why the application behaves as it does.

- PP 3.11 Modify the LabelDemo program so that it displays a fourth label, with the text of the label centered above the image.

## Writing Classes

### CHAPTER OBJECTIVES

- Discuss the structure and content of a class definition.
- Establish the concept of object state using instance data.
- Describe the effect of visibility modifiers on methods and data.
- Explore the structure of a method definition, including parameters and return values.
- Discuss the structure and purpose of a constructor.
- Explore the creation of graphical objects.
- Introduce the concepts needed to create an interactive graphical user interface.
- Explore some basic GUI components and events.

In Chapter 3, we used classes and objects for the various services they provide. That is, we used the predefined classes in the Java class library that are provided to us to make the process of writing programs easier. In this chapter, we address the heart of object-oriented programming: writing our own classes to define our own objects. This chapter explores the basics of class definitions, including the structure of methods and the scope and encapsulation of data. The Graphics Track sections of this chapter discuss how to write classes that have graphical representations and introduce the issues necessary to create a truly interactive graphical user interface.

![](img/1efaab5d34a978460f04ec9facb45c1a_183_0.png)

### 4.1 Classes and Objects Revisited

In Chapter 1, we introduced basic object-oriented concepts, including a brief overview of objects and classes. In Chapter 3, we used several predefined classes from the Java standard class library to create objects and use them for the particular functionality they provided.

In this chapter, we turn our attention to writing our own classes. Although existing class libraries provide many useful classes, the essence of object-oriented program development is the process of designing and implementing our own classes to suit our specific needs.

Recall the basic relationship between an object and a class: a class is a blueprint of an object. The class represents the concept of an object, and any object created from that class is a realization of that concept.

For example, from Chapter 3 we know that the String class represents a concept of a character string, and that each String object represents a particular string that contains specific characters.

Let's consider another example. Suppose a class called Student represents a student at a university. An object created from the Student class would represent a particular student. The Student class represents the general concept of a student, and every object created from that class represents an actual student attending the school. In a system that helps manage the business of a university, we would have one Student class and thousands of Student objects.

Recall that an object has a state, which is defined by the values of the attributes associated with that object. The attributes of a student may include the student's name, address, major, and grade point average. The Student class establishes that each student has these attributes. Each Student object stores the values of these attributes for a particular student. In Java, an object's attributes are defined by variables declared within a class.

An object also has behaviors, which are defined by the operations associated with that object. The operations of a student would include the ability to update that student's address and compute that student's current grade point average. The Student class defines the operations, such as the details of how a grade point average is computed. These operations can then be executed on (or by) a particular Student object. Note that the behaviors of an object may modify the state of that object. In Java, an object's operations are defined by methods declared within a class.

Figure 4.1 lists some examples of classes, with some attributes and operations that might be defined for objects of those classes. It's up to the program designer to determine what attributes and operations are needed, which depends on the purpose of the program and the role a particular object plays in that purpose. Consider other attributes and operations you might include for these examples.

| Class | Attributes | Operations |
| :--- | :--- | :--- |
| Student | Name<br>Address<br>Major<br>Grade point average | Set address<br>Set major<br>Compute grade point average |
| Rectangle | Length<br>Width<br>Color | Set length<br>Set width<br>Set color |
| Aquarium | Material<br>Length<br>Width<br>Height | Set material<br>Set length<br>Set width<br>Set height<br>Compute volume<br>Compute filled weight |
| Flight | Airline<br>Flight number<br>Origin city<br>Destination city<br>Current status | Set airline<br>Set flight number<br>Determine status |
| Employee | Name<br>Department<br>Title<br>Salary | Set department<br>Set title<br>Set salary<br>Compute wages<br>Compute bonus<br>Compute taxes |

FIGURE 4.1 Examples of classes and some possible attributes and operations

### SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 4.1 What is an attribute?
- SR 4.2 What is an operation?
- SR 4.3 List some attributes and operations that might be defined for a class called Book that represents a book in a library.
- SR 4.4 True or False? Explain.
  - a. We should use only classes from the Java standard class library when writing our programs—there is no need to define or use other classes.
  - b. An operation on an object can change the state of an object.
  - c. The current state of an object can affect the result of an operation on that object.
  - d. In Java, the state of an object is represented by its methods.

### 4.2 Anatomy of a Class

In all of our previous examples, we've written a single class containing a single main method. These classes represent small but complete programs. These programs often instantiated objects using predefined classes from the Java class library and used those objects for the services they provide. Those predefined classes are part of the program too, but we never really concern ourselves with them other than to know how to interact with them. We simply trust them to provide the services they promise.

Let's look at another, similar example. The RollingDice class shown in Listing 4.1 contains a main method that instantiates two Die objects (as in the singular of dice). It then rolls the dice and prints the results. It also calls several other methods provided by the Die class, such as the ability to explicitly set and get the current face value of a die.

### LISTING 4.1

```
//********************************************************************
//  RollingDice.java       Author: Lewis/Loftus
//
//  Demonstrates the creation and use of a user-defined class.
//********************************************************************

public class RollingDice
{
   //  Creates two Die objects and rolls them several times.
   //---------------------------------------------------------

   public static void main (String[] args)
   {
      Die die1, die2;
      int sum;

      die1 = new Die();
      die2 = new Die();

      die1.roll();
      die2.roll();
      System.out.println ("Die One: " + die1 + ", Die Two: " + die2);

      die1.roll();
      die2.setFaceValue(4);
   }
}
