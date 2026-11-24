
3. How would you change the **Chessboard** program if you wanted to reverse the colors (that is, make black squares white, and vice versa) without changing the constant declarations or the values of **whiteRow** and **blackRow**?

4. Change the **Chessboard** program so that the squares are 10 characters wide by 8 rows high.

5. The organizers of the chess tournament find it difficult to write in the black squares of the printed chessboard. They want you to change the program so that the black squares have a blank space in their center that is four characters wide and two lines high. (Hint: You may have to define another string constant.)

6. How many characters are stored in each of the string variables in the **Chessboard** program?

1. As noted in Chapter 1, most programming languages use the ASCII character code. C++ provides the data type **wchar_t** (for “wide character”) to accommodate larger character sets such as Unicode. In C++, the notation L'something' denotes a value of type **wchar_t**, where the **something** depends on the particular wide character set being used. We do not examine wide characters any further in this book.

2. In C++ terminology, it is said that the stream expression is “appended to” the output stream.

3. As with our earlier demonstration programs, we could have declared these constants within **main**. Here we place them before **main** as an example of what are called **global declarations**. We return to this topic in a later chapter.

4. In the C language and in prestandard C++, the standard header files end in the suffix **.h** (for example, **iostream.h**), where the **h** suggests “header file.” In ISO/ANSI C++, the standard header files no longer use the **.h** suffix.

5. The output lines are shown next to the output statement that ends each of them. There are no blank lines in the actual output from these statements.

6. The invalid concatenation expression "HI" + "there" results in a confusing syntax error message such as **INVALID POINTER ADDITION**. For now, just keep in mind that such a message may indicate a concatenation expression that doesn't include a variable.

## 3
## Numeric Types, Expressions, and Output

### KNOWLEDGE GOALS

- To understand implicit type coercion and explicit type conversion.
- To recognize and understand the purpose of function arguments.
- To learn and use additional operations associated with the string type.
- To learn how to format program statements in a clear and readable fashion.

### SKILL GOALS

*To be able to:*

- Declare named constants and variables of type int and float.
- Construct simple arithmetic expressions. Evaluate simple arithmetic expressions.
- Construct and evaluate expressions that contain multiple arithmetic operations.
- Call (invoke) a value-returning function.
- Use C++ library functions in expressions.
- Call (invoke) a void function (one that does not return a function value).
- Use C++ manipulators to format output.

In Chapter 2, we examined enough C++ syntax to be able to construct simple programs using assignment and output. We focused on the char and string types and saw how to construct expressions using the concatenation operator. In this chapter, we continue to write programs that use assignment and output, but we concentrate on additional built-in data types: int and float. These numeric types are supported by numerous operators that allow us to construct complex arithmetic expressions. We show how to make expressions even more powerful by using library functions—prewritten functions that are part of every C++ system and are available for use by any program.

We also return to the subject of formatting output. In particular, we consider the special features that C++ provides for formatting numbers as they are output. We finish by looking at some additional operations on string data.

### 3.1 Overview of C++ Data Types

The C++ built-in data types are organized into simple types, structured types, and address types (see Figure 3.1). Do not feel overwhelmed by the quantity of data types shown in Figure 3.1. Our purpose is simply to give you an overall picture of what is available in C++. This chapter concentrates on the integral and floating types. Details of the other types come later in the book. First we look at the integral types (those used primarily to represent integers), and then we consider the floating types (used to represent real numbers containing decimal points).

### 3.2 Numeric Data Types

You already are familiar with the basic concepts of integer and real numbers in math. However, as used on a computer, the corresponding data types have certain limitations.

#### Integral Types

The data types char, short, int, and long are known as integral types (or integer types) because they refer to integer values—that is, whole numbers with no fractional part. (We postpone talking about the remaining integral type, bool, until Chapter 5.) In C++, the simplest form of integer value is a sequence of one or more digits:

```
22 16 1 498 0 4600
```

Commas are not allowed.

In most cases, a minus sign preceding an integer value makes the integer negative:

```
-378 -912
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_155_0.png)

FIGURE 3.1 C++ Data Types

The exception is when you explicitly add the reserved word unsigned to the data type name:

`unsigned int`

An unsigned integer value is assumed to be only positive or zero. The unsigned types are used primarily in specialized situations. We rarely use unsigned in this book.

The data types char, short, int, and long are intended to represent different sizes of integers, from smaller (fewer bits) to larger (more bits). The sizes are machine dependent; that is, they may vary from machine to machine. The following table shows sample ranges:

| Type | Size In Bytes* | Minimum Value* | Maximum Value* |
| :--- | :--- | :--- | :--- |
| char | 1 | –128 | 127 |
| unsigned char | 1 | 0 | 255 |
| short | 2 | –32,768 | 32,767 |
| unsigned short | 2 | 0 | 65,535 |
| int | 4 | –2,147,483,648 | +2,147,483,647 |
| unsigned int | 4 | 0 | +4,294,967,295 |
| long | 8 | –9,223,372,036,854,775,808 | +9,223,372,036,854,775,807 |
| unsigned long | 8 | 0 | +18,446,744,073,709,551,615 |

*These values are for one particular machine. Your machine's values may be different.

On another machine, the size of an **int** might be the same as the size of a **long**. In general, the more bytes in the memory cell, the larger the integer value that can be stored there.

Although we used the **char** type in Chapter 2 to store character data such as 'A', C++ classifies **char** as an integral type because it also allows **char** to be used for storing integer values with a very limited range.

**int** is by far the most common data type for manipulating integer data. In the **LeapYear** program created in Chapter 1, the identifier, **year**, is of data type **int**. You nearly always use **int** for manipulating integer values, but sometimes you have to use **long** if your program requires values larger than the maximum **int** value. (On an embedded computer, such as the controller for a microwave oven, the range of **int** values might be from -32,768 through +32,767. More commonly, **int**s range from -2,147,483,648 through +2,147,483,647.) If your program tries to compute a value larger than your machine's maximum value, the result is *integer overflow*. Some machines display an error message when overflow occurs, but others don't. We talk more about overflow in later chapters.

One caution about integer values in C++: A literal constant beginning with a zero is taken to be an octal (base-8) number instead of a decimal (base-10) number. Thus, if you write

015

the C++ compiler takes this to mean the decimal number 13. If you aren't familiar with the octal number system, don't worry about why octal 15 is the same as decimal 13. The important thing to remember is that you should not start a decimal integer constant with a zero (unless you simply want the number 0, which is the same in both octal and decimal). In Chapter 10, we discuss the various integral types in more detail.

#### Floating-Point Types

Floating-point types (or floating types), the second major category of simple types in C++, are used to represent real numbers. Floating-point numbers have an integer part and a fractional part, with a decimal point in between. Either the integer part or the fractional part, but not both, may be missing. Here are some examples: 18.0 127.54 0.57 4. 193145.8523 .8
