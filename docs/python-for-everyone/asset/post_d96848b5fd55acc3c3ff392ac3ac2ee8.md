
Here is a sample dialog; the user input is in color:

```
Please enter an integer between 1000 and 999999: 23456
23,456
```

## P2.15 Printing a grid

Write a program that prints the following grid to play tic-tac-toe.

```
+---+---+---+
|   |   |   |
+---+---+---+
|   |   |   |
+---+---+---+
|   |   |   |
+---+---+---+
|   |   |   |
+---+---+---+
```

Of course, you could simply write seven statements of the form

```
print("+---+---+---")
```

You should do it the smart way, though. Declare string variables to hold two kinds of patterns: a comb-shaped pattern and the bottom line. Print the comb three times and the bottom line once.

## P2.16

Write a program that reads a five-digit positive integer and breaks it into a sequence of individual digits. For example, the input 16384 is displayed as

```
1 6 3 8 4
```

## P2.17

Write a program that reads two times in military format (0900, 1730) and prints the number of hours and minutes between the two times. Here is a sample run. User input is in color:

```
Please enter the first time: 0900
Please enter the second time: 1730
8 hours 30 minutes
```

Extra credit if you can deal with the case where the first time is later than the second:

```
Please enter the first time: 1730
Please enter the second time: 0900
15 hours 30 minutes
```

## P2.18 Writing large letters

A large letter H can be produced like this:

```
*   *
*   *
*****
*   *
*   *
```

It can be declared as a string literal like this:

```
LETTER_H = "*   *\n*   *\n*****\n*   *\n*   *"
```

(The \n escape sequence denotes a “newline” character that causes subsequent characters to be printed on a new line.) Do the same for the letters E, L, and O. Then write the message

```
H
E
L
L
O
```

in large letters.

## P2.19

Write a program that transforms numbers 1, 2, 3, ..., 12 into the corresponding month names January, February, March, ..., December. Hint: Make a very long string "January February March ..." in which you add spaces such that each month name has the same length. Then concatenate the characters of the month that you want. If you are bothered by the trailing spaces, use the strip method to remove them.

![](img/750b92790cdabe8df976962ba8bc905d_105_0.png)

## P2.20

Write a program that prints a Christmas tree:

![](img/750b92790cdabe8df976962ba8bc905d_105_1.png)

Remember to use escape sequences.

## P2.21

Easter Sunday is the first Sunday after the first full moon of spring. To compute the date, you can use this algorithm, invented by the mathematician Carl Friedrich Gauss in 1800:

- 1. Let y be the year (such as 1800 or 2001).
- 2. Divide y by 19 and call the remainder a. Ignore the quotient.
- 3. Divide y by 100 to get a quotient b and a remainder c.
- 4. Divide b by 4 to get a quotient d and a remainder e.
- 5. Divide 8 * b + 13 by 25 to get a quotient g. Ignore the remainder.
- 6. Divide 19 * a + b - d - g + 15 by 30 to get a remainder h. Ignore the quotient.
- 7. Divide c by 4 to get a quotient j and a remainder k.
- 8. Divide a + 11 * h by 319 to get a quotient m. Ignore the remainder.
- 9. Divide 2 * e + 2 * j - k - h + m + 32 by 7 to get a remainder r. Ignore the quotient.
- 10. Divide h - m + r + 90 by 25 to get a quotient n. Ignore the remainder.
- 11. Divide h - m + r + n + 19 by 32 to get a remainder p. Ignore the quotient.

Then Easter falls on day p of month n. For example, if y is 2001:

```
a = 6       h = 18      n = 4
b = 20, c = 1   j = 0, k = 1    p = 15
d = 5, e = 0    m = 0
g = 6       r = 6
```

Therefore, in 2001, Easter Sunday fell on April 15. Write a program that prompts the user for a year and prints out the month and day of Easter Sunday.

## P2.22

Write a program that initializes a string variable and prints the first three characters, followed by three periods, and then the last three characters. For example, if the string is initialized to "Mississippi", then print Mis...ppi.

## Graphics P2.23

Write a graphics program that draws your name in red, contained inside a blue rectangle.

## Graphics P2.24

Write a graphics program that draws two solid squares: one in pink and one in purple. Use a standard color for one of them and a custom color for the other.

## Graphics P2.25

Write a program to plot the following face.

![](img/750b92790cdabe8df976962ba8bc905d_106_0.png)

## Graphics P2.26

Draw a “bull’s eye”—a set of concentric rings in alternating black and white colors.

![](img/750b92790cdabe8df976962ba8bc905d_106_1.png)

## Graphics P2.27

Write a program that draws a picture of a house. It could be as simple as the accompanying figure, or if you like, make it more elaborate (3-D, skyscraper, marble columns in the entryway, whatever). Use at least three different colors.

![](img/750b92790cdabe8df976962ba8bc905d_106_2.png)

## Graphics P2.28

Draw the coordinate system figure shown in Section 2.6.2.

## Graphics P2.29

Modify the flag.py program in How To 2.2 to draw a flag with three horizontal colored stripes, such as the German flag.

## Graphics P2.30

Write a program that displays the Olympic rings. Color the rings in the Olympic colors.

![](img/750b92790cdabe8df976962ba8bc905d_106_3.png)

## Graphics P2.31

Make a bar chart to plot the following data set. Label each bar.

| Bridge Name | Longest Span (ft) |
| :--- | :--- |
| Golden Gate | 4,200 |
| Brooklyn | 1,595 |
| Delaware Memorial | 2,150 |
| Mackinac | 3,800 |

## Business P2.32

The following pseudocode describes how a bookstore computes the price of an order from the total price and the number of books that were ordered.

```
Read the total book price and the number of books.
Compute the tax (7.5 percent of the total book price).
Compute the shipping charge ($2 per book).
The price of the order is the sum of the total book price, the tax, and the shipping charge.
Print the price of the order.
```

Translate this pseudocode into a Python program.

## Business P2.33

The following pseudocode describes how to turn a string containing a ten-digit phone number (such as "4155551212") into a more readable string with parentheses and dashes, like this: "(415) 555-1212".

```
Take the string consisting of the first three characters and surround it with "(" and ")". This is the area code.
Concatenate the area code, the string consisting of the next three characters, a hyphen, and the string consisting of the last four characters. This is the formatted number.
```

Translate this pseudocode into a Python program that reads a telephone number into a string variable, computes the formatted number, and prints it.

## Business P2.34

The following pseudocode describes how to extract the dollars and cents from a price given as a floating-point value. For example, a price of 2.95 yields values 2 and 95 for the dollars and cents.

```
Convert the price to an integer and store it in a variable dollars.
Multiply the difference price - dollars by 100 and add 0.5.
Convert the result to an integer and store it in a variable cents.
```

Translate this pseudocode into a Python program. Read a price and print the dollars and cents. Test your program with inputs 2.95 and 4.35.

## Business P2.35

Giving change. Implement a program that directs a cashier how to give change. The program has two inputs: the amount due and the amount received from the customer. Display the dollars, quarters, dimes, nickels, and pennies that the customer should receive in return. In order to avoid roundoff errors, the program user should supply both amounts in pennies, for example 274 instead of 2.74.

![](img/750b92790cdabe8df976962ba8bc905d_107_0.png)

## Business P2.36

An online bank wants you to create a program that shows prospective customers how their deposits will grow. Your program should read the initial balance and the annual interest rate. Interest is compounded monthly. Print out the balances after the first three months. Here is a sample run:

```
Initial balance: 1000
Annual interest rate in percent: 6.0
After first month: 1005.00
After second month: 1010.03
After third month: 1015.08
```

## Business P2.37

A video club wants to reward its best members with a discount based on the member's number of movie rentals and the number of new members referred by the member. The discount is in percent and is equal to the sum of the rentals and the
