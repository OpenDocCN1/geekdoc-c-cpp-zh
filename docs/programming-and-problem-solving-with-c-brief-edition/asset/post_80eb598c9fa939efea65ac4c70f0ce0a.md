
CalcPay is an example of a function that doesn't return a value to its caller. Instead, it just performs some action and then quits. We refer to a function like this as a non-value-returning function, a void-returning function, or, most briefly, a void function. In some programming languages, a void function is known as a procedure.

Void function (procedure) A function that does not return a function value to its caller and is invoked as a separate statement.

Value-returning function A function that returns a single value to its caller and is invoked from within an expression.

Void functions are invoked differently from value-returning functions. With a value-returning function, the function call appears in an expression. With a void function, the function call is a separate, standalone statement. In the LeapYear program, main calls the IsLeapYear function using an expression like this:

```
if (IsLeapYear(year))
```

By comparison, a call to a void function has the flavor of a command or built-in instruction:

```
DoThis (x, y, z);
DoThat();
```

For the next few chapters, we won't be writing our own functions (except main). Instead, we'll be concentrating on how to use existing functions, including functions for performing stream input and output. Some of these functions are value-returning functions; others are void functions. Again, we emphasize the difference in how you invoke these two kinds of functions: A call to a value-returning function occurs in an expression, whereas a call to a void function occurs as a separate statement.

- 3.6.1 Where do arguments appear, and what is their purpose? (pp. 109–110)
- 3.6.2 Write an expression that computes the square root of 17.5. (p. 111)
- 3.6.3 How does a call to a void function differ from a call to a value-returning function? (pp. 112–113)
- 3.6.4 What does the computer do to main when a function is invoked? (p. 110)
- 3.6.5 What are in libraries and what are they used for? (p. 111)
- 3.6.6 How does a programmer use a library? (p. 112)

## 3.7 Formatting Output

To format a program's output means to control how it appears visually on the screen or on a printout. In Chapter 2, we considered two kinds of output formatting: creating extra blank lines by using the endl manipulator and inserting blanks within a line by putting extra blanks into literal strings. In this section, we examine how to format the output values themselves.

### Integers and Strings

By default, consecutive integer and string values are output with no spaces between them. If the variables i, j, and k contain the values 15, 2, and 6, respectively, the statement

```
cout << "Results: " << i << j << k;
```

outputs the following stream of characters:

Results: 1526

Without spacing between the numbers, this output is difficult to interpret.

To separate the output values, you could print a single blank (as a char constant) between the numbers:

```
cout << "Results: " << i << ' ' << j << ' ' << k;
```

This statement produces the following output:

Results: 15 2 6

If you want even more spacing between items, you can use literal strings containing blanks, as we discussed in Chapter 2:

```
cout << "Results: " << i << " " << j << " " << k;
```

The resulting output is shown here:

Results: 15 2 6

Another way to control the horizontal spacing of the output is to use manipulators. For some time now, we have been using the endl manipulator to terminate an output line. In C++, a manipulator is a rather curious thing that behaves like a function but travels in the disguise of a data object. Like a function, a manipulator causes some action to occur. But like a data object, a manipulator can appear in the midst of a series of insertion operations:

```
cout << someInt << endl << someFloat;
```

Manipulators are used only in input and output statements.

Here's a revised syntax template for the output statement, showing that not only arithmetic and string expressions but also manipulators are allowed:

### OutputStatement

![](img/2f70687b46b1c97cd2f65c31b526af4b_139_0.png)

The C++ standard library supplies many manipulators, but for now we look at only five of them: endl, setw, fixed, showpoint, and setprecision. The endl manipulators come for “free” when we #include the header file iostream to perform I/O. The other two manipulators, setw and setprecision, require that we also #include the header file iomanip:

```
#include <iostream>
#include <iomanip>
using namespace std;
cout << setw(5) << someInt;
```

The manipulator setw—meaning “set width”—lets us control how many character positions the next data item should occupy when it is output (setw is typically used for formatting numbers and strings, rather than char data). The argument to setw is an integer expression called the fieldwidth specification; the group of character positions is called the field. The next data item to be output is printed right-justified (filled with blanks on the left to fill up the field).

Let's look at an example. Suppose two int variables have been assigned values as follows:

```
ans = 33;
num = 7132;
```

Then the following output statements produce the output shown to their right:

| Statement | Output ( means blank) |
| :--- | :--- |
| 1. cout << setw(4) << ans << setw(5) << num << setw(4) << "HI"; | [Visual: 33 7132 HI with boxes] |
| 2. cout << setw(2) << ans << setw(4) << num << setw(2) << "HI"; | [Visual: 337132HI with boxes] |
| 3. cout << setw(6) << ans << setw(3) << "HI" << setw(5) << num; | [Visual: 33 HI 7132 with boxes] |
| 4. cout << setw(7) << "HI" << setw(4) << num; | [Visual: HI 7132 with boxes] |
| 5. cout << setw(1) << ans << setw(5) << num; | [Visual: 33 7132 with arrow and note: Field automatically expands to fit the two-digit value] |

In Example 1, each value is specified to occupy enough positions so that there is at least one space separating them. In Example 2, the values all run together because the fieldwidth specified for each value is just large enough to hold the value. This output obviously is not very readable. It’s better to make the fieldwidth larger than the minimum size required so that some space is left between values. Example 3 includes extra blanks for readability;

Example 4 does not. In Example 5, the fieldwidth is not large enough for the value in ans, so it automatically expands to make room for all of the digits.

Setting the fieldwidth is a one-time action. This preference holds only for the very next item to be output. After this output, the fieldwidth resets to 0, meaning “extend the field to exactly as many positions as are needed.” For example, in the statement

```
cout << "Hi" << setw(5) << ans << num;
```

the fieldwidth resets to 0 after ans is output. As a result, we get the output

```
Hi 337132
```

Here is a short program that illustrates these manipulators, followed by the output.

![](img/2f70687b46b1c97cd2f65c31b526af4b_141_0.png)

Output:

![](img/2f70687b46b1c97cd2f65c31b526af4b_141_1.png)

### Floating-Point Numbers

You can specify a fieldwidth for floating-point values just as for integer values. When doing so, you must remember to allow for the decimal point when you specify the number of character positions. For example, the value 4.85 requires four output positions, not three.
If x contains the value 4.85, the statement

```
cout << setw(4) << x << endl
     << setw(6) << x << endl
     << setw(3) << x << endl;
```

produces the following output:

```
4.85
4.85
4.85
```

In the third line, a fieldwidth of 3 isn't sufficient, so the field automatically expands to accommodate the number.

Several other issues arise when we are working with the output of floating-point numbers.
First, large floating-point values are printed in scientific (E) notation. The value 123456789.5
may print on some systems as

```
1.23457E+08
```

You can use the manipulator named fixed to force all subsequent floating-point output to
appear in decimal form rather than scientific notation:

```
cout << fixed << 3.8 * x;
```

Second, if the number is a whole number, C++ doesn't print a decimal point. Thus the
value 95.0 is output as

```
95
```

To force decimal points to be displayed in subsequent floating-point output, even for whole
numbers, you can use the manipulator showpoint:

```
cout << showpoint << floatVar;
```

Third, you often would like to control the number of decimal places (digits to the right
of the decimal point) that are displayed. If your program is supposed to print the 5% sales
tax on a certain amount, for example, the statement

```
cout << "Tax is $" << price * 0.05;
```

may produce the following output:

```
Tax is $17.7435
```

Obviously, you would prefer to display the result to two decimal places. To do so, use the
setprecision manipulator as follows:

```
cout << fixed << setprecision(2) << "Tax is $" << price * 0.05;
```
