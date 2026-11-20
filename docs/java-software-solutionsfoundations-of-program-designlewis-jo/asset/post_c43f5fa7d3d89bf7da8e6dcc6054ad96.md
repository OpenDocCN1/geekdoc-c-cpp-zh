
separated using the underscore character. For example, the constant describing the maximum occupancy of a theater could be declared as follows:

```
final int MAX_OCCUPANCY = 427;
```

The compiler will produce an error message if you attempt to change the value of a constant once it has been given its initial value. This is another good reason to use constants. Constants prevent inadvertent coding errors because the only valid place to change their value is in the initial assignment.

There is a third good reason to use constants. If a constant is used throughout a program and its value needs to be modified, then you have to change it in only one place. For example, if the capacity of the theater changes (because of a renovation) from 427 to 535, then you have to change only one declaration, and all uses of MAX_OCCUPANCY automatically reflect the change. If the literal 427 had been used throughout the code, each use would have to be found and changed. If you were to miss any uses of the literal value, problems would surely arise.

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 2.9 What is a variable declaration?

- SR 2.10 Given the following variable declarations, answer each question.

  ```
  int count = 0, value, total;
  final int MAX_VALUE = 100;
  int myValue = 50;
  ```

  - a. How many variables are declared?
  - b. What is the type of these declared variables?
  - c. Which of the variables are given an initial value?
  - d. Based on the above declarations, is the following assignment statement legal? Explain.
    myValue = 100;
  - e. Based on the above declarations is the following assignment statement legal? Explain.
    MAX_VALUE = 50;

- SR 2.11 Your program needs a variable of type int to hold the number of CDs in a music collection. The initial value should be zero. Write a declaration statement for the variable.

- SR 2.12 Your program needs a variable of type int to hold the number of feet in a mile (5,280). Write a declaration statement for the variable.

- SR 2.13 Briefly describe three reasons for using a constant in a program instead of a literal value.

## 2.3 Primitive Data Types

There are eight *primitive data types* in Java: four subsets of integers, two subsets of floating point numbers, a character data type, and a boolean data type. Everything else is represented using objects. Let's examine these eight primitive data types in some detail.

### Integers and Floating Points

Java has two basic kinds of numeric values: integers, which have no fractional part, and floating points, which do. There are four integer data types (byte, short, int, and long) and two floating point data types (float and double). All of the numeric types differ by the amount of memory space used to store a value of that type, which determines the range of values that can be represented. The size of each data type is the same for all hardware platforms. All numeric types are *signed*, meaning that both positive and negative values can be stored in them. Figure 2.2 summarizes the numeric primitive types.

**KEY CONCEPT** Java has two kinds of numeric values: integers and floating point. There are four integer data types and two floating point data types.

Recall from our discussion in Chapter 1 that a bit can be either a 1 or a 0. Because each bit can represent two different states, a string of N bits can be used to represent 2^N different values. Appendix B describes number systems and these kinds of relationships in more detail.

When designing programs, we sometimes need to be careful about picking variables of appropriate size so that memory space is not wasted. This occurs in situations where memory space is particularly restricted, such as a program that runs on a personal data assistant (PDA). In such cases, we can choose a variable's data type accordingly. For example, if the value of a particular variable will not

| Type | Storage | Min Value | Max Value |
| :--- | :--- | :--- | :--- |
| byte | 8 bits | –128 | 127 |
| short | 16 bits | –32,768 | 32,767 |
| int | 32 bits | –2,147,483,648 | 2,147,483,647 |
| long | 64 bits | –9,223,372,036,854,775,808 | 9,223,372,036,854,775,807 |
| float | 32 bits | Approximately –3.4E+38 with 7 significant digits | Approximately 3.4E+38 with 7 significant digits |
| double | 64 bits | Approximately –1.7E+308 with 15 significant digits | Approximately 1.7E+308 with 15 significant digits |

FIGURE 2.2 The Java numeric primitive types

vary outside of a range of 1 to 1000, then a two-byte integer (short) is large enough to accommodate it. On the other hand, when it's not clear what the range of a particular variable will be, we should provide a reasonable, even generous, amount of space. In most situations memory space is not a serious restriction, and we can usually afford generous assumptions.

Note that even though a float value supports very large (and very small) numbers, it has only seven significant digits. Therefore, if it is important to accurately maintain a value such as 50341.2077, we need to use a double.

As we've already discussed, a literal is an explicit data value used in a program. The various numbers used in programs such as Facts and Addition and PianoKeys are all integer literals. Java assumes all integer literals are of type int, unless an L or l is appended to the end of the value to indicate that it should be considered a literal of type long, such as 45L.

Likewise, Java assumes that all floating point literals are of type double. If we need to treat a floating point literal as a float, we append an F or f to the end of the value, as in 2.718F or 123.45f. Numeric literals of type double can be followed by a D or d if desired.

![](img/1efaab5d34a978460f04ec9facb45c1a_96_0.png)

An integer literal is composed of a series of digits followed by an optional suffix to indicate that it should be considered a integer. Negation of a literal is considered a separate operation.

- Examples:
  - 5
  - 2594
  - 4920328L

The following are examples of numeric variable declarations in Java:

```
int answer = 42;
byte smallNumber1, smallNumber2;
long countedStars = 86827263927L;
float ratio = 0.2363f;
double delta = 453.523311903;
```

### Characters

Characters are another fundamental type of data used and managed on a computer. Individual characters can be treated as separate data items, and, as we've seen in several examples, they can be combined to form character strings.

A character literal is expressed in a Java program with single quotes, such as 'b' or 'J' or ';'. You will recall that string literals are delineated using double quotation marks, and that the String type is not a primitive data type in Java; it is a class name. We discuss the String class in detail in the next chapter.

Note the difference between a digit as a character (or part of a string) and a digit as a number (or part of a larger number). The number 602 is a numeric value that can be used in an arithmetic calculation. But in the string "602 Greenbriar Court" the 6, 0, and 2 are characters, just like the rest of the characters that make up the string.

The characters we can manage are defined by a character set, which is simply a list of characters in a particular order. Each programming language supports a particular character set that defines the valid values for a character variable in that language. Several character sets have been proposed, but only a few have been used regularly over the years. The ASCII character set is a popular choice. ASCII stands for the American Standard Code for Information Interchange. The basic ASCII set uses seven bits per character, providing room to support 128 different characters, including:

- uppercase letters, such as 'A', 'B', and 'C'
- lowercase letters, such as 'a', 'b', and 'c'
- punctuation, such as the period ('.'), semicolon (';'), and comma (',')
- the digits '0' through '9'
- the space character, ' '
- special symbols, such as the ampersand ('&'), vertical bar ('|'), and backslash ('\\')
- control characters, such as the carriage return, null, and end-of-text marks

The control characters are sometimes called nonprinting or invisible characters because they do not have a specific symbol that represents them. Yet they are as valid as any other character and can be stored and used in the same ways. Many control characters have special meaning to certain software applications.

As computing became a worldwide endeavor, users demanded a more flexible character set containing other language alphabets. ASCII was extended to use eight bits per character, and the number of characters in the set doubled to 256. The extended ASCII contains many accented and diacritical characters used in languages other than English.

**KEY CONCEPT** Java uses the 16-bit Unicode character set to represent character data.
