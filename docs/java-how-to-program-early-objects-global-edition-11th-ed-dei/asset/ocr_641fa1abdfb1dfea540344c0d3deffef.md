| Type | Valid promotions |
| :--- | :--- |
| double | None |
| float | double |
| long | float or double |
| int | long, float or double |
| char | int, long, float or double |
| short | int, long, float or double (but not char) |
| byte | short, int, long, float or double (but not char) |
| boolean | None (boolean values are not considered to be numbers in Java) |

Fig. 6.4 | Promotions allowed for primitive types.

the conversion to occur—otherwise a compilation error occurs. This enables you to “take control” from the compiler. You essentially say, “I know this conversion might cause loss of information, but for my purposes, that’s fine.” Suppose method square calculates the square of an integer and thus requires an int argument. To call square with a double argument named doubleValue, we would be required to write the method call as

```
square((int) doubleValue)
```

This method call explicitly casts (converts) doubleValue’s value to a temporary integer for use in method square. Thus, if doubleValue’s value is 4.5, the method receives the value 4 and returns 16, not 20.25.

> Common Programming Error 6.7 Casting a primitive-type value to another primitive type may change the value if the new type is not a valid promotion. For example, casting a floating-point value to an integer value may introduce truncation errors (loss of the fractional part) into the result.

# 6.8 Java API Packages

As you’ve seen, Java contains many predefined classes that are grouped into categories of related classes called packages. Together, these are known as the Java Application Programming Interface (Java API), or the Java class library. A great strength of Java is the Java API’s thousands of classes. Some key Java API packages that we use in this book are described in Fig. 6.5, which represents only a small portion of the reusable components in the Java API.

| Package | Description |
| :--- | :--- |
| java.awt.event | The Java Abstract Window Toolkit Event Package contains classes and interfaces that enable event handling for GUI components in both the java.awt and javax.swing packages. (See Chapter 26, Swing GUI Components: Part 1, and Chapter 35, Swing GUI Components: Part 2.) |

Fig. 6.5 | Java API packages (a subset). (Part 1 of 2).