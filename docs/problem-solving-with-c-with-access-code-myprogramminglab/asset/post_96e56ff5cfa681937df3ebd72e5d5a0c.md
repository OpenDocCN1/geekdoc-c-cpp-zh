
## Designing Input and Output

Input and output, or, as it is often called, I/O, is the part of the program that the user sees, so the user will not be happy with a program unless the program has well-designed I/O.

When the computer executes a cin statement, it expects some data to be typed in at the keyboard. If none is typed in, the computer simply waits for it. The program must tell the user when to type in a number (or other data item). The computer will not automatically ask the user to enter data. That is why the sample programs contain output statements like the following:

```
cout << "Enter the number of candy bars in a package\n";
cout << "and the weight in ounces of one candy bar.\n";
cout << "Then press return.\n";
```

These output statements prompt the user to enter the input. Your programs should always prompt for input.

When entering input from a terminal, the input appears on the screen as it is typed in. Nonetheless, the program should always write out the input values some time before it ends. This is called echoing the input, and it serves as a check to see that the input was read in correctly. Just because the input looks good on the screen when it is typed in does not mean that it was read correctly by the computer. There could be an unnoticed typing mistake or other problem. Echoing input serves as a test of the integrity of the input data.

### PROGRAMMING TIP Line Breaks in I/O

It is possible to keep output and input on the same line, and sometimes it can produce a nicer interface for the user. If you simply omit a \n or endl at the end of the last prompt line, then the user's input will appear on the same line as the prompt. For example, suppose you use the following prompt and input statements:

```
cout << "Enter the cost per person: $";
cin >> cost_per_person;
```

When the cout statement is executed, the following will appear on the screen:

```
Enter the cost per person: $
```

When the user types in the input, it will appear on the same line, like this:

```
Enter the cost per person: $1.25
```

- 8. Give an output statement that will produce the following message on the screen:
  > The answer to the question of Life, the Universe, and Everything is 42.

- 9. Give an input statement that will fill the variable the_number (of type int) with a number typed in at the keyboard. Precede the input statement with a prompt statement asking the user to enter a whole number.

- 10. What statements should you include in your program to ensure that, when a number of type double is output, it will be output in ordinary notation with three digits after the decimal point?

- 11. Write a complete C++ program that writes the phrase Hello world to the screen. The program does nothing else.

- 12. Write a complete C++ program that reads in two whole numbers and outputs their sum. Be sure to prompt for input, echo input, and label all output.

- 13. Give an output statement that produces the new-line character and a tab character.

- 14. Write a short program that declares and initializes double variables one, two, three, four, and five to the values 1.000, 1.414, 1.732, 2.000, and 2.236, respectively. Then write output statements to generate the following legend and table. Use the tab escape sequence \t to line up the columns. If you are unfamiliar with the tab character, you should experiment with it while doing this exercise. A tab works like a mechanical stop on a typewriter. A tab causes output to begin in a next column, usually a multiple of eight spaces away. Many editors and most word processors will have adjustable tab stops. Our output does not.

The output should be:

| N | Square Root |
|---|---|
| 1 | 1.000 |
| 2 | 1.414 |
| 3 | 1.732 |
| 4 | 2.000 |
| 5 | 2.236 |

## 2.3 DATA TYPES AND EXPRESSIONS

> They'll never be happy together. He's not her type.
> OVERHEARD AT A COCKTAIL PARTY

### The Types int and double

Conceptually, the numbers 2 and 2.0 are the same number. But C++ considers them to be of different types. The whole number 2 is of type int; the number 2.0 is of type double, because it contains a fraction part (even though the fraction is 0). Once again, the mathematicians of computer programming are a bit different from what you may have learned in mathematics classes. Something about the practicalities of computers makes a computer's numbers differ from the abstract definitions of these numbers. The whole numbers in C++ behave as you would expect them to. The type int holds no surprises. But values of type double are more troublesome. Because it can store only a limited number of significant digits, the computer stores numbers of type double as approximate values. Numbers of type int are stored as exact values. The precision with which double values are stored varies from one computer to another, but you can expect them to be stored with 14 or more digits of accuracy. For most applications this is likely to be sufficient, though subtle problems can occur even in simple cases. Thus, if you know that the values in some variable will always be whole numbers in the range allowed by your computer, it is best to declare the variable to be of type int.

Number constants of type double are written differently from those of type int. Constants of type int must not contain a decimal point. Constants of type double may be written in either of two forms. The simple form for double constants is like the everyday way of writing decimal fractions. When

### What Is Doubled?

Why is the type for numbers with a fraction part called double? Is there a type called “single” that is half as big? No, but something like that is true. Many programming languages traditionally used two types for numbers with a fractional part. One type used less storage and was very imprecise (that is, it did not allow very many significant digits). The second type used double the amount of storage and was therefore much more precise; it also allowed numbers that were larger (although programmers tend to care more about precision than about size). The kind of numbers that used twice as much storage were called double-precision numbers; those that used less storage were called single-precision. Following this tradition, the type that (more or less) corresponds to this double-precision type was named double in C++. The type that corresponds to single-precision in C++ was called float. C++ also has a third type for numbers with a fractional part, which is called long double. These types are described in the subsection entitled “Other Number Types.” However, we will rarely use the types float and long double in this book.

written in this form, a double constant must contain a decimal point. There is, however, one thing that constants of type double and constants of type int have in common: No number in C++ may contain a comma.

The more complicated notation for constants of type double is frequently called scientific notation or floating-point notation and is particularly handy for writing very large numbers and very small fractions. For instance,

3.67 × 10^17

which is the same as

367000000000000000.0

is best expressed in C++ by the constant 3.67e17. The number

5.89 × 10^-6

which is the same as

0.00000589

is best expressed in C++ by the constant 5.89e-6. The e stands for exponent and means “multiply by 10 to the power that follows.”

This e notation is used because keyboards normally have no way to write exponents as superscripts. Think of the number after the e as telling you the direction and number of digits to move the decimal point. For example, to change 3.49e4 to a numeral without an e, you move the decimal point four places to the right to obtain 34900.0, which is another way of writing the same number. If the number after the e is negative, you move the decimal point the indicated number of spaces to the left, inserting extra zeros if need be. So, 3.49e-2 is the same as 0.0349.

The number before the e may contain a decimal point, although it is not required. However, the exponent after the e definitely must not contain a decimal point.

Since computers have size limitations on their memory, numbers are typically stored in a limited number of bytes (that is, a limited amount of storage). Hence, there is a limit to how large the magnitude of a number can
