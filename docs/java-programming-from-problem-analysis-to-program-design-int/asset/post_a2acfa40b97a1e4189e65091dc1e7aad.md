
## Strings and the Operator +

One of the most common operations performed on strings is the concatenation operation, which allows a string to be appended at the end of another string. The operator + can be used to concatenate (or join) two strings as well as a string and a numeric value or a character.

Next we illustrate how the operator + works with strings. Consider the following expression:

```
"Sunny" + "Day"
```

This expression evaluates to

```
"Sunny Day"
```

Now consider the following expression:

```
"Amount Due = $" + 576.35
```

When the operator + evaluates, the numeric value 576.35 is converted to the string "576.35", which is then concatenated with the string:

```
"Amount Due = $"
```

Therefore, the expression "Amount Due = $" + 576.35 evaluates to

```
"Amount Due = $576.35"
```

Example 2-10 further explains how the operator + works with the String data type.

### EXAMPLE 2-10

Consider the following expression:

```
"The sum = " + 12 + 26
```

This expression evaluates to

```
"The sum = 1226"
```

This is not what you might have expected. Rather than adding 12 and 26, the values 12 and 26 are concatenated. This is because the associativity of the operator + is from left to right, so the operator + is evaluated from left to right. The expression

```
"The sum = " + 12 + 26
```

is evaluated as follows:

```
"The sum = " + 12 + 26 = ("The sum = " + 12) + 26
                         = "The sum = 12" + 26
                         = "The sum = 12" + 26
                         = "The sum = 1226"
```

Now consider the following expression:

```
"The sum = " + (12 + 26)
```

This expression evaluates as follows:
"The sum = " + (12 + 26)
- "The sum = " + 38
- "The sum = 38"

Next, consider the expression:
12 + 26 + " is the sum"
This expression evaluates as follows:
- 12 + 26 + " is the sum"
- (12 + 26) + " is the sum"
- 38 + " is the sum"
- "38 is the sum"

Now consider the expression:
"The sum of " + 12 + " and " + 26 + " = " + (12 + 26)
Notice the parentheses around 12 + 26. This expression evaluates as follows:
"The sum of " + 12 + " and " + 26 + " = " + (12 + 26)
- "The sum of 12" + " and " + 26 + " = " + (12 + 26)
- "The sum of 12 and " + 26 + " = " + (12 + 26)
- "The sum of 12 and 26" + " = " + (12 + 26)
- "The sum of 12 and 26 = " + (12 + 26)
- "The sum of 12 and 26 = " + 38
- "The sum of 12 and 26 = 38"

The following Java program shows the effect of the preceding statements:

```java
// This program illustrates how the String concatenation works.
public class Example2_10
{
    public static void main(String[] args)
    {
        System.out.println("The sum = " + 12 + 26);
        System.out.println("The sum = " + (12 + 26));
        System.out.println(12 + 26 + " is the sum");
        System.out.println("The sum of " + 12 + " and " + 26
                + " = " + (12 + 26));
    }
}
```

### Sample Run:

```
The sum = 1226
The sum = 38
38 is the sum
The sum of 12 and 26 = 38
```

> The class String contains many useful methods to manipulate strings. We will take a closer look at this class in Chapter 3 and illustrate how to manipulate strings. The complete description of this class can be found at the Web site http://java.sun.com/javase/7/docs/api/.

## Input

As noted earlier, the main objective of Java programs is to perform calculations and manipulate data. Recall that the data must be loaded into main memory before it can be manipulated. In this section, you will learn how to put data into the computer's memory. Storing data in the computer's memory is a two-step process:

- 1. Instruct the computer to allocate memory.
- 2. Include statements in the program to put the data into the allocated memory.

### Allocating Memory with Named Constants and Variables

When you instruct the computer to allocate memory, you tell it what names to use for each memory location and what type of data to store in those locations. Knowing the location of the data is essential because data stored in one memory location might be needed at several places in the program. As you learned earlier, knowing what data type you have is crucial for performing accurate calculations. It is also critical to know whether your data must remain constant throughout program execution or whether it could change.

Some data must not be changed. For example, the pay rate might be the same for all part-time employees. The value in a conversion formula that converts inches into centimeters is fixed, because 1 inch is always equal to 2.54 centimeters. When stored in memory, this type of data must be protected from accidental changes during program execution. In Java, you can use a named constant to instruct a program to mark those memory locations in which data is constant throughout program execution.

Named constant: A memory location whose content is not allowed to change during program execution.

To allocate memory, we use Java's declaration statements. The syntax to declare a named constant is:

```
static final dataType IDENTIFIER = value;
```

In Java, static and final are reserved words. The reserved word final specifies that the value stored in the identifier is fixed and cannot be changed.

> NOTE In syntax, the shading indicates the part of the definition that is optional.

Because the reserved word static is shaded, it may or may not appear when a named constant is declared. The section, Creating a Java Application Program, later in this chapter, explains when this reserved word might be required. Also, notice that the identifier for a named constant is in uppercase letters. This is because Java programmers typically use uppercase letters for a named constant. (If the name of a named constant is a combination of more than one word, called a run-together-word, then the words are separated using an underscore; see the next example.)

### EXAMPLE 2-11

Consider the following Java statements:

```
final double CENTIMETERS_PER_INCH = 2.54;
final int NO_OF_STUDENTS = 20;
final char BLANK = ' ';
final double PAY_RATE = 15.75;
```

The first statement tells the compiler to allocate enough memory to store a value of type double, call this memory space CENTIMETERS_PER_INCH, and store the value 2.54 in it. Throughout a program that uses this statement, whenever the conversion formula is needed, the memory space CENTIMETERS_PER_INCH can be accessed. The other statements have similar meanings.

> NOTE As noted earlier, the default type of floating-point numbers is double. Therefore, if you declare a named constant of type float, then you must specify that the value is of type float as follows:

```
final float PAY_RATE = 15.75f;
```

otherwise, the compiler will generate an error message. Notice that in 15.75f, the letter f at the end specifies that 15.75 is a float value. Recall that the memory size for float values is 4 bytes; for double values, 8 bytes. We will mostly use the type double to work with floating-point values.

Using a named constant to store fixed data, rather than using the data value itself, has one major advantage. If the fixed data changes, you do not need to edit the entire program and change the old value to the new value. Instead, you can make the change at just one place, recompile the program, and execute it using the new value throughout. In addition, by storing a value and referring to that memory location whenever the value is needed, you avoid typing the same value again and again and you prevent typos. If you misspell the name of the location, the computer might warn you through an error message, but it will not warn you if the value is mistyped.

Certain data must be modifiable during program execution. For example, after each test, a student’s average test score may change; the number of tests also changes. Similarly, after each pay increase, an employee’s salary changes. This type of data must be stored in memory cells whose contents can be modified during program execution. In Java, memory cells whose contents can be modified during program execution are called variables.

**Variable:** A memory location whose content may change during program execution.

The syntax for declaring one variable or multiple variables is:

```
dataType identifier1, identifier2, ..., identifierN;
```

### EXAMPLE 2-12

Consider the following statements:

```
double amountDue;
int counter;
char ch;
int num1, num2;
```

The first statement tells the compiler to allocate enough memory to store a value of type double and call it amountDue. Statements 2 and 3 have similar conventions. The fourth statement tells the compiler to allocate two different memory spaces (each large enough to store a value of the type int), name the first memory space num1, and name the second memory space num2.

> **NOTE** Java programmers typically use lowercase letters to declare variables. If a variable name is a combination of more than one word, then the first letter of each word, except the first word, is uppercase. (For example, see the variable amountDue in the preceding example.)

From now on, when we say “variable,” we mean a variable memory location.
