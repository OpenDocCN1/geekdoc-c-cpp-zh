
SR 2.27 What value is contained in the integer variable result after the following sequence of statements is executed?

result = 27;
result = result + 3;
result = result / 7;
result = result * 2;

SR 2.28 What value is contained in the integer variable result after the following sequence of statements is executed?

int base;
int result;
base = 5;
result = base + 3;
base = 7;

SR 2.29 What is an assignment operator?

SR 2.30 If an integer variable weight currently holds the value 100, what is its value after the following statement is executed? Explain.

weight -= 17;

## 2.5 Data Conversion

Because Java is a strongly typed language, each data value is associated with a particular type. It is sometimes helpful or necessary to convert a data value of one type to another type, but we must be careful that we don't lose important information in the process. For example, suppose a short variable that holds the number 1000 is converted to a byte value. Because a byte does not have enough bits to represent the value 1000, some bits would be lost in the conversion, and the number represented in the byte would not keep its original value.

A conversion between one primitive type and another falls into one of two categories: widening conversions and narrowing conversions. Widening conversions are the safest because they usually do not lose information. They are called widening conversions because they go from one data type to another type that uses an equal or greater amount of space to store the value. Figure 2.5 lists the Java widening conversions.

For example, it is safe to convert from a byte to a short because a byte is stored in 8 bits and a short is stored in 16 bits. There is no loss of information. All widening conversions that go from an integer type to another integer type, or from a floating point type to another floating point type, preserve the numeric value exactly.

| From | To |
| --- | --- |
| byte | short, int, long, float, or double |
| short | int, long, float, or double |
| char | int, long, float, or double |
| int | long, float, or double |
| long | float or double |
| float | double |

### FIGURE 2.5 Java widening conversions

> KEY CONCEPT
> Narrowing conversions should be avoided because they can lose information.

Although widening conversions do not lose any information about the magnitude of a value, the widening conversions that result in a floating point value can lose precision. When converting from an int or a long to a float, or from a long to a double, some of the least significant digits may be lost. In this case, the resulting floating point value will be a rounded version of the integer value, following the rounding techniques defined in the IEEE 754 floating point standard.

Narrowing conversions are more likely to lose information than widening conversions are. They often go from one type to a type that uses less space to store a value, and therefore some of the information may be compromised. Narrowing conversions can lose both numeric magnitude and precision. Therefore, in general, they should be avoided. Figure 2.6 lists the Java narrowing conversions.

An exception to the space-shrinking situation in narrowing conversions is when we convert a byte (8 bits) or short (16 bits) to a char (16 bits). These are still considered narrowing conversions, because the sign bit is incorporated into the new character value. Since a character value is unsigned, a negative integer will be converted into a character that has no particular relationship to the numeric value of the original integer.

| From | To |
| --- | --- |
| byte | char |
| short | byte or char |
| char | byte or short |
| int | byte, short, or char |
| long | byte, short, char, or int |
| float | byte, short, char, int, or long |
| double | byte, short, char, int, long, or float |

### FIGURE 2.6 Java narrowing conversions

Note that boolean values are not mentioned in either widening or narrowing conversions. A boolean value cannot be converted to any other primitive type and vice versa.

### Conversion Techniques

In Java, conversions can occur in three ways:

- assignment conversion
- promotion
- casting

Assignment conversion occurs when a value of one type is assigned to a variable of another type during which the value is converted to the new type. Only widening conversions can be accomplished through assignment. For example, if money is a float variable and dollars is an int variable, then the following assignment statement automatically converts the value in dollars to a float:

```
money = dollars;
```

Therefore, if dollars contains the value 25, after the assignment, money contains the value 25.0. However, if we attempt to assign money to dollars, the compiler will issue an error message alerting us to the fact that we are attempting a narrowing conversion that could lose information. If we really want to do this assignment, we have to make the conversion explicit by using a cast.

Conversion via promotion occurs automatically when certain operators need to modify their operands in order to perform the operation. For example, when a floating point value called sum is divided by an integer value called count, the value of count is promoted to a floating point value automatically, before the division takes place, producing a floating point result:

```
result = sum / count;
```

A similar conversion is taking place when a number is concatenated with a string. The number is first converted (promoted) to a string, then the two strings are concatenated.

Casting is the most general form of conversion in Java. If a conversion can be accomplished at all in a Java program, it can be accomplished using a cast. A cast is a Java operator that is specified by a type name in parentheses. It is placed in front of the value to be converted. For example, to convert money to an integer value, we could put a cast in front of it:

```
dollars = (int) money;
```

The cast returns the value in money, truncating any fractional part. If money contained the value 84.69, then after the assignment, dollars would contain the value 84. Note, however, that the cast does not change the value in money. After the assignment operation is complete, money still contains the value 84.69.

Casts are helpful in many situations where we need to treat a value temporarily as another type. For example, if we want to divide the integer value total by the integer value count and get a floating point result, we could do it as follows:

```
result = (float) total / count;
```

First, the cast operator returns a floating point version of the value in total. This operation does not change the value in total. Then, count is treated as a floating point value via arithmetic promotion. Now the division operator will perform floating point division and produce the intended result. If the cast had not been included, the operation would have performed integer division and truncated the answer before assigning it to result. Also note that because the cast operator has a higher precedence than the division operator, the cast operates on the value of total, not on the result of the division.

### SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 2.31 Why are widening conversions safer than narrowing conversions?
- SR 2.32 Identify each of the following conversions as either a widening conversion or a narrowing conversion.
  - a. int to long
  - b. int to byte
  - c. byte to short
  - d. byte to char
  - e. short to double
- SR 2.33 Assuming result is a float variable and value is an int variable, what type of variable will value be after the following assignment statement is executed? Explain.

```
result = value;
```

- SR 2.34 Assuming result is a float variable that contains the value 27.32 and value is an int variable that contains the value 15, what are the values of each of the variables after the following assignment statement is executed? Explain.

value = (int) result;

- SR 2.35 Given the following declarations, what result is stored by each of the following assignment statements.

int iResult, num1 = 17, num2 = 5;
double fResult, val1 = 12.0, val2 = 2.34;

a. iResult = num1 / num2;
b. fResult = num1 / num2;
c. fResult = val1 / num2;
d. fResult = (double) num1 / num2;
e. iResult = (int) val1 / num2;

## 2.6 Interactive Programs

It is often useful to design a program to read data from the user interactively during execution. That way, new results can be computed each time the program is run, depending on the data that is entered.

### The Scanner Class

The Scanner class, which is part of the standard Java class library, provides convenient methods for reading input values of various types. The input could come from various sources, including data typed interactively by the user or data stored in a file. The Scanner class can also be used to parse the character string into separate pieces. Figure 2.7 lists some of the methods provided by the Scanner class.

> **KEY CONCEPT**
> The Scanner class provides methods for reading input of various types from various sources.

We must first create a Scanner object in order to invoke its methods. Objects in Java are created using the new operator. The following declaration creates a Scanner object that reads input from the keyboard:

```
Scanner scan = new Scanner (System.in);
```

This declaration creates a variable called scan that represents a Scanner object. The object itself is created by the new operator and a call to a special method
