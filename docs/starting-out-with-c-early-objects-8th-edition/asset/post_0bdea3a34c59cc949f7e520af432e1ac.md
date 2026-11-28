
The prompt should ask the user a question, or tell the user to enter a specific value. For example, the code we just examined from Program 3-1 displays the following prompt:

What is the length of the rectangle?

This tells the user to enter the rectangle's length. After the prompt displays, the program uses cin to read a value from the keyboard and store it in the length variable.

Notice that the << and >> operators appear to point in the direction that data is flowing. It may help to think of them as arrows. In a statement that uses cout, the << operator always points toward cout, as shown here. This indicates that data is flowing from a variable or a literal to the cout object.

```
cout << "What is the length of the rectangle? ";
cout << "What is the length of the rectangle? ";
```

In a statement that uses cin, the >> operator always points toward the variable receiving the value. This indicates that data is flowing from the cin object to a variable.

```
cin >> length;
cin >> length;
```

The cin object causes a program to wait until data is typed at the keyboard and the [Enter] key is pressed. No other lines will be executed until cin gets its input.

When the user enters characters from the keyboard, they are temporarily placed in an area of memory called the input buffer, or keyboard buffer. When cin reads them, it automatically converts them to the data type of the variable where the input data will be stored. For example, if the user types 10, it is read as the characters '1' and '0', but cin is smart enough to know this will have to be converted to the int value 10 before it is stored in length. If the user enters a floating-point number like 10.7, however, there is a problem. cin knows such a value cannot be stored in an integer variable, so it stops reading when it gets to the decimal point, leaving the decimal point and the rest of the digits in the input buffer. This can cause a problem when the next value is read in. Program 3-2 illustrates this problem.

## Program 3-2

```
// This program illustrates what can happen when a
// floating-point number is entered for an integer variable.
#include <iostream>
using namespace std;

int main()
{
   int intNumber;
   double floatNumber;

   cout << "Input a number. ";
   cin >> intNumber;
   cout << "Input a second number.\n";
   cin >> floatNumber;
   cout << "You entered: " << intNumber
        << " and " << floatNumber << endl;

   return 0;
}
```

## Program Output with Example Input Shown in Bold

```
Input a number. 12.3[Enter]
Input a second number.
You entered: 12 and 0.3
```

Let's look more closely at what occurred in Program 3-2. When prompted for the first number, the user entered 12.3 from the keyboard. However, because cin was reading a value into intNumber, an integer variable, it stopped reading when it got to the decimal point, and a 12 was stored in intNumber. When the second cin statement needed a value to read into floatNumber, it found that it already had a value in the input buffer, the .3 left over from the user's first input. Instead of waiting for the user to enter a second number, the .3 was read in and stored in floatNumber.

Later you will learn how to prevent something like this from happening, but for now this illustrates the need to provide the user with clear prompts. If the user had been specifically prompted to enter an integer for the first number, there would have been less chance of a problem occurring.

> NOTE: Remember to include the iostream file in any program that uses cout or cin.

## Entering Multiple Values

You can use cin to input multiple values at once. Program 3-3 is a modified version of Program 3-1 that does this.

## Program 3-3

```
// This program calculates and displays the area of a rectangle.
#include <iostream>
using namespace std;

int main()
{
   int length, width, area;

   cout << "This program calculates the area of a rectangle.\n";

   // Have the user input the rectangle's length and width
   cout << "Enter the length and width of the rectangle ";
   cout << "separated by a space.\n";
   cin >> length >> width;

   // Compute and display the area
   area = length * width;
   cout << "The area of the rectangle is " << area << endl;
   return 0;
}
```

## Program Output with Example Input Shown in Bold

This program calculates the area of a rectangle.
Enter the length and width of the rectangle separated by a space.
**10 20[Enter]**
The area of the rectangle is 200

Line 14 waits for the user to enter two values. The first is assigned to `length` and the second to `width`.

```
cin >> length >> width;
```

In the example output, the user entered 10 and 20, so 10 is stored in `length` and 20 is stored in `width`.

Notice the user separates the numbers by spaces as they are entered. This is how `cin` knows where each number begins and ends. It doesn't matter how many spaces are entered between the individual numbers. For example, the user could have entered

10 20

**NOTE:** The **[Enter]** key must be pressed after the last number is entered.

You can also read multiple values of different data types with a single `cin` statement. This is shown in Program 3-4.

## Program 3-4

```
// This program demonstrates how cin can read multiple values
// of different data types.
#include <iostream>
using namespace std;

int main()
{
   int whole;
   double fractional;
   char letter;

   cout << "Enter an integer, a double, and a character: ";
   cin >> whole >> fractional >> letter;

   cout << "whole: " << whole << endl;
   cout << "fractional: " << fractional << endl;
   cout << "letter: " << letter << endl;
   return 0;
}
```

## Program 3-4 (continued)

```
Program Output with Example Input Shown in Bold
Enter an integer, a double, and a character: 4 5.7 b[Enter]
whole: 4
fractional: 5.7
letter: b
```

As you can see in the example output, and in Figure 3-1, the values are stored in the order entered in their respective variables.

## Figure 3-1

![](img/34e6087a6b084e502c9233c5b61bc3ee_108_0.png)

But what if the user had entered the values in the wrong order, as shown in the following sample run?

```
Program 3-4 Output with Different Example Input Shown in Bold
Enter an integer, a double, and a character: 5.7 4 b[Enter]
whole: 5
fractional: 0.7
letter: 4
```

Because the data was not entered in the specified order, there is a complete mix-up of what value is stored for each variable. Figure 3-2 illustrates what happens.

## Figure 3-2

![](img/34e6087a6b084e502c9233c5b61bc3ee_108_1.png)

The cin statement on line 13 reads 5 for int variable whole, .7 for double variable fractional, and 4 for char variable letter. The character b is left in the input buffer. For a program to function correctly it is important that the user enter data values in the order the program expects to receive them, and not enter a floating-point number when an integer is expected.

## Checkpoint

- 3.1 What header file must be included in programs using cin?
- 3.2 What is the >> symbol called?
- 3.3 Where does cin read its input from?
- 3.4 True or False: cin requires the user to press the [Enter] key after entering data.
- 3.5 Assume value is an integer variable. If the user enters 3.14 in response to the following programming statement, what will be stored in value?

cin >> value;

- 3.6 A program has the following variable definitions.

long miles;
int feet;
double inches;

Write a single cin statement that reads a value into each of these variables.

- 3.7 The following program will run, but the user will have difficulty understanding what to do. How would you improve the program?

```
// This program multiplies two numbers and displays the result.
#include <iostream>
using namespace std;

int main()
{
   double first, second, product;
   cin >> first >> second;
   product = first * second;
   cout << product;
   return 0;
}
```

- 3.8 Complete the following program skeleton so it asks for the user's weight (in pounds) and displays the equivalent weight in kilograms.

```
#include <iostream>
using namespace std;

int main()
{
   double pounds, kilograms;

   // Write a prompt to tell the user to enter his or her weight
   // in pounds.
   // Write code here that reads in the user's weight in pounds.
   // The following line does the conversion.

   kilograms = pounds / 2.2;

   // Write code here that displays the user's weight in kilograms.

   return 0;
}
```
