
![](img/88ab59a8a914ad6d2054af193af2fe40_342_0.png)

There are no examples this time; there were quite enough examples in this chapter anyway! The time has come now when you should be able to think of your own examples to try ...

![](img/88ab59a8a914ad6d2054af193af2fe40_342_1.png)

Only one exercise this time, but make sure that you do it a few times!

- 20.1. Write a program. It can do anything you like as long as it uses most of the Java that you have seen and used up to now. When you have finished and tested this program, write another. Remember that the only way to become a good programmer is to practise.

![](img/88ab59a8a914ad6d2054af193af2fe40_343_0.png)

This is the end of the book.

Congratulations on getting this far. You’ll probably be quite relieved to have made it here. You’ll certainly have seen and learned a lot. Remember that learning to program is difficult and if you’ve got this far you’ve achieved something that should make you rather proud.

This chapter has shown you just a few of the other features that are available in Java. You should now be able to find out more about these and also about the ones that haven’t been mentioned. You should be able to understand and use a Java reference book and you should be able to develop more and more as a programmer.

In a way, the end of this book is just a beginning. Programming is a skill that develops with practice. Even the most experienced programmer is always learning: Programmers will always be learning a new language or a new technique. As computers develop in the future so will the languages that are used to program them. There is no end to this in sight. Hopefully you are now in a good position to start to become a programmer.

Remember that you have not just learned Java. You have learned programming. Virtually all the ideas and techniques you have seen and used in Java are also available in other languages. The syntax will be slightly different but that is all that you will have to learn when you come to a new language. You’ll know what you need to do and will just have to look up the syntax. The hard work is done.

What you need to do now is practise. When you’ve done that, do some more. The more you write programs the better you become at it and the easier and more natural it becomes. Many programmers find programming an extremely rewarding and creative process. Hopefully you’ll come to believe that too.

Our job here is done. Now it’s down to you. Whether you’re going to go on and learn more Java or whether it’s going to be a different language we wish you the best of luck. Remember to keep on learning. Onward!

![](img/88ab59a8a914ad6d2054af193af2fe40_344_0.png)

## Java Reference & Examples

![](img/88ab59a8a914ad6d2054af193af2fe40_344_0.png)

Every programmer, even the most experienced, works with a handy language reference beside the computer. No programmer can be expected to remember all the fiddly little details of the syntax of a modern programming language and it is essential that you get used to using a reference. In the future that might be a book describing all of the Java language but for the moment this section will do.

This chapter gives you examples of all of the Java you've seen in this book, all arranged in the same place. It's in just about the same order as the book and the sections are numbered (there's a small contents list at the start) so that you can (hopefully!) easily find the example you need. If you're lucky, some of the examples here might slot right into the program you're trying to write.

If you can't find what you need here you can also try looking through the solutions to the exercises. One of the best ways of working out how to write a program is to look at a program that does something similar; you might even be able to adapt something, failing that, there's always the index!

### Contents

- 1. Comments 328
- 2. Basic structure 329
- 3. Defining attributes or variables 329
- 4. Defining constants 329
- 5. Types 329
- 6. Converting between types 329
- 7. Assignments 330
- 8. Operators 330
- 9. Output 331
- 10. Input 331
- 11. Defining a class 331
- 12. Using a class 332
- 13. Conditional statements – if 332
- 14. Conditional statements – switch 334
- 15. Loops – for loops 334
- 16. Loops – while loops 335
- 17. Loops – do ... while loops 335
- 18. Method prototypes 336
- 19. Method parameters – value parameters 336
- 20. Method parameters – reference parameters 336
- 21. Static methods 336
- 22. Arrays 337
- 23. Array lists 337

### 1. Comments

Any line starting // is a comment.

```
// This is a comment
// So is this
```

Any part of a line after a // is also a comment.

```
x = 0; // This explains why that is complicated
```

Any section of a program enclosed between /* and */ is also a comment.

```
/*
 * Anything that appears here is a comment.
 */
```

### 2. Basic structure

Any file containing a Java program or class definition starts with a comment describing its purpose and providing other useful information. The basic structure after this follows a set pattern.

```
// Any included libraries or files
public class someclass {
    // Attributes
    // Methods
    // main method (if included)
}
```

### 3. Defining attributes or variables

An attribute variable has an identifier (name) and a type. It is our convention that attributes are always declared to be private, so that they may only be accessed by methods of the class.

```
public int aNumber;
public String aName;
public boolean finished;
```

The variable can also be given an initial value.

```
public int aNumber = 0;
public String aName = "Elvis";
public boolean finished = false;
```

### 4. Defining constants

Constant values are declared in a similar way to variables. Constant values cannot be changed.

```
final int MAXTURNS = 10;
final String BOOK = "How to Program Using Java";
final double PI = 3.1415;
```

### 5. Types

The following data types have been used in this book:

- int an integer – positive or negative (or 0)
- double a floating-point number
- char a single character
- String a sequence of characters
- boolean a boolean value – true or false
- ArrayList a collection of other values

### 6. Converting between types

The names of these types can be used to convert values between types. This process is known as casting.

```
public int aNumber = 11;
public double aDouble;
aDouble = double (aNumber);
```

### 7. Assignments

Variables are assigned values in assignment statements:

```
aNumber = 10;
aString = "hello";
aDouble = 3.1415;
```

The right-hand side can be an expression.

```
aNumber = 10 + 2;
aString = "hello " + "world";
aDouble = 1.5 * 3.2;
```

Identifiers can appear on both sides of the assignment operator.

```
aNumber = anotherNumber + 10;
aNumber = aNumber + 1;
```

Various shorthand forms for common operations exist.

```
aNumber ++; // aNumber is incremented
aNumber --; // aNumber is decremented
aNumber += 3; // 3 is added to aNumber
aNumber -= 4; // 4 is subtracted from aNumber
aNumber /= 2; // aNumber is divided by 2
aNumber *= 4; // aNumber is multiplied by 4
```

### 8. Operators

There are four basic arithmetic operators. In order of precedence they are:

- / Division
- * Multiplication
- + Addition (of numbers) or concatenation (of strings)
- - Subtraction

These work as expected for numeric data.

```
aNumber = 2 + 2; // assigns 4
aDouble = 1.5 + 3.7; // assigns 5.2
```

The addition operator concatenates two strings.

```
aString = "Elvis " + "the Duck"; // assigns "Elvis the Duck" (without the quotes)
```

Operators are applied in order of precedence. The order is as in the table above.

```
aNumber = 10 + 6 / 2; // aNumber is assigned 13
aNumber = 10 / 2 + 3; // aNumber is assigned 8
aNumber = 10 + 3 * 2; // aNumber is assigned 16
```

The order can be affected by adding brackets.

```
aNumber = (10 + 6) / 2; // aNumber is assigned 8
```

```
aNumber = 10 / (2 * 3); // aNumber is assigned 2
aNumber = (10 + 3) * 2; // aNumber is assigned 26
```

### 9. Output

Values are displayed on the screen using `System.out.print` and `System.out.println`. The first prints the string supplied as its argument, and the second does exactly the same but also moves output to the next line after printing.

```
System.out.print ("hello");
System.out.println (aNumber);
```

Numeric values can be included in the argument:

```
System.out.print ("The number is " + aNumber);
```

If quotes are required in the output they are preceded with \.

```
System.out.println ("*\\"hello\\"");
```

### 10. Input

We have used our own `Console` class for reading values from the user.

```
aNumber = Console.readInt ();
aString = Console.readString ();
aDouble = Console.readDouble ();
aChar = Console.readChar ();
```

The `Console` class is not standard Java. The listing of the class included at the end of this section shows the standard Java that is implementing the class.

### 11. Defining a class

A class is defined in a `.java` file. The name of the class is defined, together with its private and public sections.

```
public class Duck {
  // Private Attributes
  // Public Methods
}
```

Attributes are defined in the private section.

```
public class Duck {
  private String name;
  private int age;
  private double value;
  // public methods
}
```

Methods are defined in the public section. There must be a constructor and there are usually selectors and mutators.

```
public class Duck {
  private String name;
  private int age;
  private double value;
```
