
| Package | Provides support to |
|---|---|
| java.applet | Create programs (applets) that are easily transported across the Web. |
| java.awt | Draw graphics and create graphical user interfaces; AWT stands for Abstract Windowing Toolkit. |
| java.beans | Define software components that can be easily combined into applications. |
| java.io | Perform a wide variety of input and output functions. |
| java.lang | General support; it is automatically imported into all Java programs. |
| java.math | Perform calculations with arbitrarily high precision. |
| java.net | Communicate across a network. |
| java.rmi | Create programs that can be distributed across multiple computers; RMI stands for Remote Method Invocation. |
| java.security | Enforce security restrictions. |
| java.sql | Interact with databases; SQL stands for Structured Query Language. |
| java.text | Format text for output. |
| java.util | General utilities. |
| javax.swing | Create graphical user interfaces with components that extend the AWT capabilities. |
| javax.xml.parsers | Process XML documents; XML stands for eXtensible Markup Language. |

FIGURE 3.2 Some packages in the Java standard class library

Figure 3.2 describes some of the packages that are part of the Java standard class library. These packages are available on any platform that supports Java software development. Some of these packages support highly specific programming techniques and will not come into play in the development of basic programs.

Various classes of the Java API are discussed throughout this book. For convenience we include in the book some documentation (like Figure 3.2) on the classes we’ll use, but it’s also very important for you to know how to get more information about the Java API classes. The online Java API documentation is an invaluable resource for any Java programmer. It is a Web site that contains pages on each class in the standard Java API, listing and describing the methods in each one.

Figure 3.3 shows one page of this documentation. Links on the side allow you to examine particular packages and jump to particular classes. Take some time to get comfortable navigating this site and learning how the information is organized. The entire set of Java API documentation can be downloaded so that you have a local copy always available, or you can rely on the online version.

![](img/1efaab5d34a978460f04ec9facb45c1a_148_0.png)

FIGURE 3.3 A page from the online Java API documentation

## The import Declaration

The classes of the java.lang package are automatically available for use when writing a Java program. To use classes from any other package, however, we must either fully qualify the reference or use an import declaration. Recall that the example programs that use the Scanner class include an import declaration.

When you want to use a class from a class library in a program, you could use its fully qualified name, including the package name, every time it is referenced. For example, every time you want to refer to the Scanner class that is defined in the java.util package, you could write java.util.Scanner. However, completely specifying the package and class name every time it is needed quickly becomes tiring. Java provides the import declaration to simplify these references.

The `import` declaration specifies the packages and classes that will be used in a program so that the fully qualified name is not necessary with each reference. As we've seen, the following is an example of an `import` declaration:

```
import java.util.Scanner;
```

This declaration asserts that the `Scanner` class of the `java.util` package may be used in the program. Once this `import` declaration is made, it is sufficient to use the simple name `Scanner` when referring to that class in the program.

If two classes from two different packages have the same name, `import` declarations will not suffice because the compiler won't be able to figure out which class is being referenced in the flow of the code. When such situations arise, which is rare, the fully qualified names should be used in the code.

Another form of the `import` declaration uses an asterisk (*) to indicate that any class inside the package might be used in the program. Therefore, the following declaration allows all classes in the `java.util` package to be referenced in the program without qualifying each reference:

```
import java.util.*;
```

If only one class of a particular package will be used in a program, it is usually better to name the class specifically in the `import` declaration. However, if two or more will be used, the * notation is usually fine.

The classes of the `java.lang` package are automatically imported because they are fundamental and can be thought of as basic extensions to the language. Therefore, any class in the `java.lang` package, such as `System` and `String`, can be used without an explicit `import` declaration. It's as if all program files automatically contain the following declaration:

```
import java.lang.*;
```

> **KEY CONCEPT**
> 
> All classes of the `java.lang` package are automatically imported for every program.

## SELF-REVIEW QUESTIONS _(see answers in Appendix N)_

- SR 3.10 What is a Java package?
- SR 3.11 What does the java.net package contain? The javax.swing package?
- SR 3.12 What package contains the Scanner class? The String class? The Random class? The Math class?
- SR 3.13 Using the online Java API documentation, describe the Point class.
- SR 3.14 What does an import statement accomplish?
- SR 3.15 Why doesn't the String class have to be specifically imported into our programs?

## 3.4 The Random Class

The need for random numbers occurs frequently when writing software. Games often use a random number to represent the roll of a die or the shuffle of a deck of cards. A flight simulator may use random numbers to determine how often a simulated flight has engine trouble. A program designed to help high school students prepare for the SATs may use random numbers to choose the next question to ask.

The Random class, which is part of the java.util class, represents a pseudorandom number generator. A random number generator picks a number at random out of a range of values. A program that serves this role is technically pseudorandom, because a program has no means to actually pick a number randomly. A pseudorandom number generator performs a series of complicated calculations, based on an initial seed value, and produces a number. Though they are technically not random (because they are calculated), the values produced by a pseudorandom number generator usually appear random, at least random enough for most situations.

> KEY CONCEPT
> A pseudorandom number generator performs a complex calculation to create the illusion of randomness.

Figure 3.4 lists some of the methods of the Random class. The nextInt method can be called with no parameters, or we can pass it a single integer value. The version that takes no parameters generates a random number across the entire range of int values, including negative numbers. Usually, though, we need a random number within a more specific range. For instance, to simulate the roll of a die, we might want a random number in the range of 1 to 6. The nextInt method returns a value that's in the range from 0 to 1 less than its parameter. For example, if we pass in 100, we'll get a return value that is greater than or equal to 0 and less than or equal to 99.

| Method | Description |
|---|---|
| Random () | Constructor: creates a new pseudorandom number generator. |
| float nextFloat () | Returns a random number between 0.0 (inclusive) and 1.0 (exclusive). |
| int nextInt () | Returns a random number that ranges over all possible int values (positive and negative). |
| int nextInt (int num) | Returns a random number in the range 0 to num-1. |

FIGURE 3.4 Some methods of the Random class
