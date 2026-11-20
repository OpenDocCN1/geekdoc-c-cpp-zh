
### LISTING 4.1 continued

```
System.out.println ("Die One: " + die1 + ", Die Two: " + die2);
sum = die1.getFaceValue() + die2.getFaceValue();
System.out.println ("Sum: " + sum);
sum = die1.roll() + die2.roll();
System.out.println ("Die One: " + die1 + ", Die Two: " + die2);
System.out.println ("New sum: " + sum);
}
}

OUTPUT

Die One: 5, Die Two: 2
Die One: 1, Die Two: 4
Sum: 5
Die One: 4, Die Two: 2
New sum: 6
```

The primary difference between this example and previous examples is that the Die class is not a predefined part of the Java class library. We have to write the Die class ourselves, defining the services we want Die objects to perform, if this program is to compile and run.

Every class can contain data declarations and method declarations, as depicted in Figure 4.2. The data declarations represent the data that will be stored in each object of the class. The method declarations define the services that those objects will provide. Collectively, the data and methods of a class are called the members of a class.

The classes we've written in previous examples follow this model as well, but contain no data at the class level and contain only one method (the main method). We'll continue to define classes like this, such as the RollingDice class, to define the starting point of a program.

True object-oriented programming, however, comes from defining classes that represent objects with well-defined state and behavior. For example, at any given moment a Die object is showing a particular face value, which we could refer to as the state of the die. A Die object also has various methods we can invoke on it, such as the ability to roll the die or get its face value. These methods represent the behavior of a die.

> KEY CONCEPT
> The heart of object-oriented programming is defining classes that represent objects with well-defined state and behavior.

![](img/1efaab5d34a978460f04ec9facb45c1a_188_0.png)

### FIGURE 4.2 The members of a class: data and method declarations

The Die class is shown in Listing 4.2. It contains two data values: an integer constant (MAX) that represents the maximum face value of the die, and an integer variable (FaceValue) that represents the current face value of the die. It also contains a constructor called Die and four regular methods: roll, setFaceValue, getFaceValue, and toString.

You will recall from Chapters 2 and 3 that constructors are special methods that have the same name as the class. The Die constructor gets called when the new operator is used to create a new instance of the Die class. The rest of the methods in the Die class define the various services provided by Die objects.

VideoNote Dissecting the Die class.

We use a header block of documentation to explain the purpose of each method in the class. This practice is not only crucial for anyone trying to understand the software, it also separates the code visually so that it's easy for the eye to jump from one method to the next while reading the code.

Figure 4.3 lists the methods of the Die class. From this point of view, it looks no different from any other class that we've used in previous examples. The only important difference is that the Die class was not provided for us by the Java standard class library. We wrote it ourselves.

The methods of the Die class include the ability to roll the die, producing a new random face value. The roll method returns the new face value to the calling method, but you can also get the current face value at any time using the getFaceValue method. The setFaceValue method sets the face value explicitly, as if you had reached over and turned the die to whatever face you wanted. The toString method of any object gets called automatically whenever you want to pass the object to a print or println method to obtain a string description of the object

### LISTING 4.2

```
//********************************************************************
//  Die.java       Author: Lewis/Loftus
//  Represents one die (singular of dice) with faces showing values
//  between 1 and 6.
//********************************************************************

public class Die
{
   private final int MAX = 6;   // maximum face value
   private int faceValue;       // current value showing on the die

   //-----------------------------------------------------------------
   //  Constructor: Sets the initial face value.
   //-----------------------------------------------------------------
   public Die()
   {
      faceValue = 1;
   }

   //-----------------------------------------------------------------
   //  Rolls the die and returns the result.
   //-----------------------------------------------------------------
   public int roll()
   {
      faceValue = (int)(Math.random() * MAX) + 1;

      return faceValue;
   }

   //-----------------------------------------------------------------
   //  Face value mutator.
   //-----------------------------------------------------------------
   public void setFaceValue(int value)
   {
      faceValue = value;
   }

   //-----------------------------------------------------------------
   //  Face value accessor.
   //-----------------------------------------------------------------
   public int getFaceValue()
```

### LISTING 4.2 continued

```
{
   return faceValue;
}
//--------------------------------
// Returns a string representation of this die.
//--------------------------------
public String toString()
{
   String result = Integer.toString(faceValue);
   return result;
}
}
```

to print. Therefore it's usually a good idea to define a toString method for most classes. The definitions of these methods have various parts, and we'll dissect them as we proceed through this chapter.

For the examples in this book, we usually store each class in its own file. Java allows multiple classes to be stored in one file. If a file contains multiple classes, only one of those classes can be declared using the reserved word public. Furthermore, the name of the public class must correspond to the name of the file. For instance, class Die is stored in a file called Die.java.

| Method | Description |
| :--- | :--- |
| Die() | Constructor: Sets the initial face value of the die to 1. |
| int roll() | Rolls the die by setting the face value to a random number in the appropriate range. |
| void setFaceValue (int value) | Sets the face value of the die to the specified value. |
| int getFaceValue() | Returns the current face value of the die. |
| String toString() | Returns a string representation of the die indicating its current face value. |

### FIGURE 4.3 Some methods of the Die class

## Instance Data

Note that in the Die class, the constant MAX and the variable faceValue are declared inside the class but not inside any method. The location at which a variable is declared defines its scope, which is the area within a program in which that variable can be referenced. By being declared at the class level (not within a method), these variables and constants can be referenced in any method of the class.

Attributes such as the variable faceValue are called instance data because new memory space is reserved for that variable every time an instance of the class that is created. Each Die object has its own faceValue variable with its own data space. That's how each Die object can have its own state. We see that in the output of the RollingDice program: one die has a face value of 5 and the other has a face value of 2. That's possible only because the memory space for the faceValue variable is created for each Die object.

> KEY CONCEPT The scope of a variable, which determines where it can be referenced, depends on where it is declared.

We can depict this situation as follows:

![](img/1efaab5d34a978460f04ec9facb45c1a_191_0.png)

The die1 and die2 reference variables point to (that is, contain the address of) their respective Die objects. Each object contains a faceValue variable with its own memory space. Thus each object can store different values for its instance data.

Java automatically initializes any variables declared at the class level. For example, all variables of numeric types such as int and double are initialized to zero. However, despite the fact that the language performs this automatic initialization, it is good practice to initialize variables explicitly (usually in a constructor) so that anyone reading the code will clearly understand the intent.

## UML Class Diagrams

Throughout this book we use UML diagrams to visualize relationships among classes and objects. UML stands for the Unified Modeling Language, which has become the most popular notation for representing the design of an object-oriented program.

Several types of UML diagrams exist, each designed to show specific aspects of object-oriented programs. We focus primarily on UML class diagrams in this book to show the contents of classes and the relationships among them.
