
Perhaps you are not one of them. Perhaps you have already programmed in Java; in C++, which is a similar object-oriented language; or in C, which, although not object oriented, has expressions, statements, and declarations that are quite similar to Java’s. Perhaps you have programmed in some other imperative language, like Fortran, Ada, Pascal, or Cobol. In that case, you will probably still recognize more in Java than in ML or Prolog. Of the three core languages of this book, Java is the one most likely to be familiar to you already. Even if you are familiar with it, you are encouraged to read this chapter anyway. Try looking at imperative programming and object-oriented programming with the eyes of a beginner. It is a good way to deepen your insight.

## 13.2 Thinking about Objects

Java is an object-oriented language. Chapter 16 will investigate more methodically what it means for a language to be object oriented. For now, here is an example to illustrate the style of programming that object-oriented languages are designed to support.

Suppose we want the computer to do something with colored points on the screen. We might start by asking two questions: What data goes into making a colored point on the screen? What should a colored point be able to do? For this example, let’s answer the first question by saying that a colored point on the screen has a position (that is, x and y coordinates) and a color. And let’s answer the second question by saying that a colored point on the screen should be able to move itself and should be able to report its position. Now imagine that we have a bunch of these points. Each one has its own x and y coordinates and color, and each one knows how to move itself and how to report its position.

![](img/59c71329d91531d37012d04b9ebf1704_228_0.png)

There is Java terminology for many of the things in this example:

- Object—Each of the colored points in the picture is an object. Each object has its own data—its own position and color—not shared with the other points.
- Field—Each object includes three fields: an x coordinate, a y coordinate, and a color.
- Method—The things that the objects know how to do are called the methods of the objects. The points all know how to move themselves and how to report their positions.
- Instance of a class—The points may be different, but they have a lot in common. They are all points, after all. They all contain three fields (not the same data, but the same kinds of data), and they have the same methods. In Java, they are all instances of the same class.

This example illustrates an object-oriented way of thinking about programming problems. You may have noticed the almost anthropomorphic descriptions of the actions a point might take: “a colored point on the screen should be able to move itself.” That is the object-oriented point of view. In object-oriented programming, programs are designed using objects—little bundles of data that know how to do things to themselves. We don’t say, “the computer knows how to move the point.” Instead we say, “the point knows how to move itself.” That makes all the difference. Object-oriented languages, like Java, are designed to make this way of thinking easier.

Here is a quick preview, a bare-bones Java definition of the Point class:

```java
public class Point {
    private int x, y;
    private Color myColor;

    public int currentX() {
        return x;
    }

    public int currentY() {
        return y;
    }

    public void move(int newX, int newY) {
        x = newX;
        y = newY;
    }
}
```

## 13.3 Simple Expressions and Statements

We will return to Java class definitions later. We will start with the simplest constructs: expressions and statements.

### Constants and Types

The primitive types of Java that you will be using are int, char, double, boolean, void, and null. (The other primitive types—byte, short, long, and float—are just specialized sizes of numbers and would not add anything to the discussion.) As was shown in Chapter 6, the Java specification says exactly what the primitive types are. Unlike many other languages, it does not leave anything about the meaning of these types up to the implementation.

The int type is the set of 32-bit, two's-complement binary numbers—that is, the set of integers in the range from -2^31 to 2^31 - 1. Constants of type int are written in the usual way (using -, not ~, for negation).

Constants of type char are written as characters with single quotes around them, like 'a'. For unusual char values, Java supports the same kind of escape sequences that ML and C do; for example, '\t' for a tab, '\n' for a linefeed, or '\'' for the single quote character. In Java, as in all the C-family languages, char is an integral type. You can assign an integer value to a char variable or use a char constant as an integer in an expression, such as 'a'+1. Not that you would, necessarily. Most Java programs ignore the integral nature of char and treat it as a distinct type, as it is in ML. The char type is the set of 16-bit, unsigned binary numbers—that is, the set of integers in the range from 0 to 2^16-1. To interpret those integral char values as written characters, Java uses the Unicode character set. This is unusual. Most languages leave the character set unspecified or specify the ASCII character set. Unicode is a much larger character set than ASCII. It tries to provide all the characters used in written texts in all the world's languages.

The double type is used to represent real numbers. It is the set of double-precision, 64-bit, floating-point numbers as defined by IEEE standard 754. For double constants, Java uses either standard decimal notation or scientific notation using e or E before the exponent. As in ML, when you use scientific notation, you do not get an integer, even if the value has no fractional part. 1e2 evaluates to the double number 100.0, not the int 100.

The boolean type includes only the constants true and false. Like ML, Java is case sensitive, so you cannot write True or TRUE to mean true. The void type is the empty set—there are no values of type void. It is used as the return type for methods that do not actually return a value. The null type contains only one value—the special constant null. You cannot declare a variable to have type null, so Java programmers are often unaware of this type. But the special constant null has to have some type, and it doesn't fit anywhere else. The null constant is a special value that can be assigned to any variable of any reference type. (In this, Java differs from C and C++, which make the integer 0, assigned to a pointer, serve a similar purpose.)

In Java, any value that is not of a primitive type is a reference to an object. The types of such values are constructed and are called reference types. There are three kinds of reference types:

- Any class name, like the Point class, is a reference type. Obviously, this type includes all references to Point objects. Less obviously, it includes references to all objects of subclasses of the Point class, which Chapter 15 will discuss further.

- Any interface name is a reference type. There will be more about interfaces in Chapter 15.

- Any array type is a reference type. For example, the type for an array of int values would be int []; the type for a two-dimensional array of references to Point objects would be Point [ ] [ ]. Chapter 14 will discuss arrays further.

Unlike ML, Java has no primitive type for strings. Instead, it has an important predefined class called String. An object of the String class contains a string of char values. A string of characters enclosed in double quotes is a string constant, much as in ML. But in Java it would be more accurate to say that a string of characters enclosed in double quotes is an instance of the String class, containing the given string of characters. For example, "Hello there" is really an object like this:

![](img/59c71329d91531d37012d04b9ebf1704_231_0.png)

### Operators for Integer Arithmetic

Java has the usual binary arithmetic operators +, -, *, and /. On integers, the / operator does integer division (like the ML div operator), discarding any remainder. The operator % gets the integer remainder, like the ML mod operator. The - operator can also be used as a unary operator, for negation. (The + operator can also be used as a unary operator, but it is not particularly useful in that capacity.)

| Java Expression | Value |
|---|---|
| 1+2*3 | 7 |
| 15/7 | 2 |
| 15%7 | 1 |
| -(5*5) | -25 |

### Operators for Real Arithmetic

The binary arithmetic operators +, -, *, and / are overloaded for real arithmetic on operands of type double. The - operator is overloaded for unary negation of a double operand.

| Java Expression | Value |
|---|---|
| 13.0+2.0 | 15.0 |
| 15.0/7.0 | 2.142857142857143 |
