
## Operator Precedence

The following table summarizes operator precedence for the C++ operators we have encountered so far, excluding the bitwise operators. (Appendix B contains the complete list.) In the table, the operators are grouped by precedence level, and a horizontal line separates each precedence level from the next-lower level.

| Operator | Associativity | Remarks |
|---|---|---|
| () | Left to right | Function call and function-style cast |
| ++ -- | Right to left | ++ and -- as postfix operators |
| ++ -- ! Unary + Unary - (cast) sizeof | Right to left | ++ and -- as prefix operators |
| * / % | Left to right | |
| + - | Left to right | |
| < <= > >= | Left to right | |
| == != | Left to right | |
| && | Left to right | |
| || | Left to right | |
| ?: | Right to left | |
| = += -= *= /= | Right to left | |

The column labeled Associativity describes grouping order. Within a precedence level, most operators group from left to right. For example,

```
a - b + c
means
(a - b) + c
and not
a - (b + c)
```

Certain operators, though, group from right to left—specifically, the unary operators, the assignment operators, and the ?: operator. Look at the assignment operators, for example. The expression sum = count = 0 means sum = (count = 0)

This associativity makes sense because the assignment operation is naturally a right-to-left operation.

A word of caution: Although operator precedence and associativity dictate the grouping of operators with their operands, C++ does not define the order in which subexpressions are evaluated. Therefore, using side effects in expressions requires extra care. For example, if i currently contains 5, the statement j = ++i + i; stores either 11 or 12 into j, depending on the particular compiler being used. Let's see why. There are three operators in this expression statement: =, ++, and +. The ++ operator has the highest precedence, so it operates just on i, not the expression i + 1. The addition operator has higher precedence than the assignment operator, giving implicit parentheses as follows:

```
j = (++i + i);
```

So far, so good. But now we ask this question: In the addition operation, is the left operand or the right operand evaluated first? The C++ language doesn't dictate the order. If a compiler generates code to evaluate the left operand first, the result is 6 + 6, or 12. Another compiler might generate code to evaluate the right operand first, yielding 6 + 5, or 11. To be assured of left-to-right evaluation in this example, you should force the ordering with two separate statements:

```
++i;
j = i + 1;
```

The moral here is that if you use multiple side effects in expressions, you increase the risk of unexpected or inconsistent results. For the newcomer to C++, it's better to avoid unnecessary side effects altogether.

## Type Coercion in Arithmetic and Relational Expressions

Suppose that an arithmetic expression consists of one operator and two operands—for example, 3.4*sum or var1/var2. If the two operands are of different data types, then one of them is temporarily promoted (or widened) to match the data type of the other. To understand exactly what promotion means, let's look at the rule for type coercion in an arithmetic expression.1

> Promotion (widening) The conversion of a value from a “lower” type to a “higher” type according to a programming language’s precedence of data types.

Step 1: Each char, short, bool, or enumeration value is promoted (widened) to int. If both operands are now int, the result is an int expression.

Step 2: If Step 1 still leaves a mixed type expression, the following precedence of types is used:

![](img/2f70687b46b1c97cd2f65c31b526af4b_360_0.png)

The value of the operand of the “lower” type is promoted to that of the “higher” type, and the result is an expression of that type.

A simple example is the expression someFloat+2. This expression has no char, short, bool, or enumeration values in it, so Step 1 leaves a mixed type expression. In Step 2, int is a “lower” type than float, so the value 2 is coerced temporarily to the float value—say, 2.0. Then the addition takes place, and the type of the entire expression is float.

This description of type coercion also holds for relational expressions such as

```
someInt <= someFloat
```

The value of someInt is temporarily coerced to floating-point representation before the comparison takes place. The only difference between arithmetic expressions and relational expressions is that the resulting type of a relational expression is always bool—the value true or false.

Here is a table that describes the result of promoting a value from one simple type to another in C++:

| From | To | Result of Promotion |
| :--- | :--- | :--- |
| double | long double | Same value, occupying more memory space |
| float | double | Same value, occupying more memory space |
| Integral type | Floating-point type | Floating-point equivalent of the integer value; fractional part is zero |
| Integral type | Its unsigned counterpart | Same value, if original number is non-negative; a radically different positive number, if original number is negative |
| Signed integral type | Longer signed integral type | Same value, occupying more memory space |
| Unsigned integral type | Longer integral type (either signed or unsigned) | Same nonnegative value, occupying more memory space |

Note: The result of promoting a char to an int is compiler dependent. Some compilers treat char as unsigned char, so promotion always yields a nonnegative integer. With other compilers, char means signed char, so promotion of a negative value yields a negative integer.

The note at the bottom of the table suggests a potential problem if you are trying to write a portable C++ program. If you use the char type only to store character data, there is no problem. C++ guarantees that each character in a machine’s character set (such as ASCII) is represented as a nonnegative value. Using character data, promotion from char to int gives the same result on any machine with any compiler.

If you try to save memory by using the char type for manipulating small signed integers, however, then promotion of these values to the int type can produce different results on different machines! That is, one machine may promote negative char values to negative int values, whereas the same program on another machine might promote negative char values to positive int values. The moral is this: Unless you are squeezed to the limit for memory space, do not use char to manipulate small signed numbers; use char only to store character data.

- 7.6.1 What is the value of y and z after executing the following statements? (p. 331)
  ```
  int x = 5;
  int y = x++;
  int z = ++x;
  ```
- 7.6.2 Give an example of a common problem associated with assignment expressions. (p. 330)
- 7.6.3 What is the difference between the && operator and the & operator? (pp. 331–332)

## The Rich Uncle

### PROBLEM

Your rich uncle has just died, and in his desk you find two wills. One of them, dated several months ago, leaves you and your relatives a substantial part of his fortune; the other, dated last week, gives everything to his next-door neighbor. Being suspicious that the second will is a forgery, you decide to write a program to analyze writing style and compare the wills. The program reads and categorizes each character. When the entire file has been read, it prints a summary table showing the percentage of uppercase letters, lowercase letters, decimal digits, blanks, and end-of-sentence punctuation marks in the data file. The names of the input and output files are read from the keyboard. The name of the input file should be printed on the output.

### INPUT

Text on a file whose name is read from the keyboard.

### OUTPUT

A table giving the name of each category and the percentage of the total that the category represents on the file whose name is read from the keyboard.

### DISCUSSION

Doing this task by hand would be tedious but quite straightforward. You would set up five stacks to make hash marks, one for each of the categories of symbols to be counted. You would then read the text character by character, determine in which category to put each character, and make a hash mark in the appropriate place.

You can look at a character and tell immediately which category to mark. You can simulate “looking” with an if statement with branches for the uppercase letters, the lowercase letters, the digits, a blank, and end-of-sentence punctuation marks. An uppercase letter is defined as one between “A” and “Z” inclusive; a lowercase letter is defined as one between “a” and “z” inclusive. But wait: Before you start writing algorithms to recognize these categories, shouldn’t you look in the library to see if they already exist? Sure enough, header file <cctype> contains functions to recognize uppercase letters, lowercase letters, and digits.

Another function recognizes whitespace. Will that do for counting blanks? Function isspace returns true if the argument is a blank, newline, tab, carriage return, or form feed. The problem specifies a count of the number of blanks. A newline might function as the end of a word like a blank, but the problem doesn’t ask for the number of words; it asks for the number of blanks.

There is a function to recognize punctuation, but not end-of-sentence punctuation. The problem doesn’t state what end-of-sentence marks are. What kinds of sentences are there? Regular sentences, ending in a period; questions, ending in a question mark; and exclamations, ending in an exclamation mark.

Here is a summary of the function in <ctype.h> that we will use:

- `isupper()` Returns 1 if its argument is an uppercase letter
- `islower()` Returns 1 if its argument is a lowercase letter
- `isdigit()` Returns 1 if its argument is a numeric digit

These functions don’t return Boolean values. How can they be used in a Boolean expression? They return an int value that is nonzero (coerced to true in an if or While condition) or 0 (coerced to false in an if or While condition). We have more to say about these functions in Chapter 9.

### ASSUMPTIONS

File is not empty.

| Main | Level 0 |
| :--- | :--- |
| Open files for processing | |
| IF files not errored okay | |
| Write error message | |
| return 1 | |
| Get a character | |
