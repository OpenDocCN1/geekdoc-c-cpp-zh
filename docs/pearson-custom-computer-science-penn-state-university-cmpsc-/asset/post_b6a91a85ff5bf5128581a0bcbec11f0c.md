
## Program 22 (continued)

```
cout << "Enter a number: ";
cin >> number; // Read an integer
cout << "Enter a character: ";
ch = cin.get(); // Read a character
cout << "Thank You!\n";
return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter a number: 100 [Enter]
Enter a character: Thank You!

When this program runs, line 12 lets the user enter a number, but it appears as though the statement in line 14 is skipped. This happens because `cin >>` and `cin.get` use slightly different techniques for reading data.

In the example run of the program, when line 12 executed, the user entered 100 and pressed the [Enter] key. Pressing the [Enter] key causes a newline character ( '\n' ) to be stored in the keyboard buffer, as shown in Figure 5. The `cin >>` statement in line 12 begins reading the data that the user entered, and stops reading when it comes to the newline character. This is shown in Figure 6. The newline character is not read, but remains in the keyboard buffer.

## Figure 5

![](img/ea048bc65e8ee21d98a0fbb890f80641_128_0.png)

## Figure 6

![](img/ea048bc65e8ee21d98a0fbb890f80641_128_1.png)

When the `cin.get` function in line 14 executes, it begins reading the keyboard buffer where the previous input operation stopped. That means that `cin.get` reads the newline character, without giving the user a chance to enter any more input. You can remedy this situation by using the `cin.ignore` function, described in the following section.

## Using cin.ignore

To solve the problem previously described, you can use another of the cin object's member functions named ignore. The cin.ignore function tells the cin object to skip one or more characters in the keyboard buffer. Here is its general form:

```
cin.ignore(n, c);
```

The arguments shown in the parentheses are optional. If used, n is an integer and c is a character. They tell cin to skip n number of characters, or until the character c is encountered. For example, the following statement causes cin to skip the next 20 characters or until a newline is encountered, whichever comes first:

```
cin.ignore(20, '\n');
```

If no arguments are used, cin will skip only the very next character. Here's an example:

```
cin.ignore();
```

Program 23, which is a modified version of Program 22, demonstrates the function. Notice that a call to cin.ignore has been inserted in line 13, right after the cin >> statement.

## Program 23

```
// This program successfully uses both
// cin >> and cin.get() for keyboard input.
#include <iostream>
using namespace std;

int main()
{
   char ch;
   int number;

   cout << "Enter a number: ";
   cin >> number;
   cin.ignore(); // Skip the newline character
   cout << "Enter a character: ";
   ch = cin.get();
   cout << "Thank You!\n";
   return 0;
}
```

## Program Output with Example Input Shown In Bold

Enter a number: 100 [Enter]
Enter a character: Z [Enter]
Thank You!

## string Member Functions and Operators

C++ string objects also have a number of member functions. For example, if you want to know the length of the string that is stored in a string object, you can call the object's length member function. Here is an example of how to use it.

```
string state = "Texas";
int size = state.length();
```

The first statement creates a string object named state and initializes it with the string "Texas". The second statement defines an int variable named size and initializes it with the length of the string in the state object. After this code executes, the size variable will hold the value 5.

Certain operators also work with string objects. One of them is the + operator. You have already encountered the + operator to add two numeric quantities. Because strings cannot be added, when this operator is used with string operands it concatenates them, or joins them together. Assume we have the following definitions and initializations in a program.

```
string greeting1 = "Hello ";
string greeting2;
string name1 = "World";
string name2 = "People";
```

The following statements illustrate how string concatenation works.

```
greeting2 = greeting1 + name1; // greeting2 now holds "Hello World"
greeting1 = greeting1 + name2; // greeting1 now holds "Hello People"
```

Notice that the string stored in greeting1 has a blank as its last character. If the blank were not there, greeting2 would have been assigned the string "HelloWorld".

The last statement in the previous example could also have been written using the += combined assignment operator, to achieve the same result:

```
greeting1 += name2;
```

## More Mathematical Library Functions

CONCEPT: The C++ runtime library provides several functions for performing complex mathematical operations.

Earlier in this chapter you learned to use the pow function to raise a number to a power. The C++ library has numerous other functions that perform specialized mathematical operations. These functions are useful in scientific and special-purpose programs. Table 13 shows several of these, each of which requires the cmath header file.

| Function | Example | Description |
|---|---|---|
| abs | `y = abs(x);` | Returns the absolute value of the argument. The argument and the return value are integers. |
| cos | `y = cos(x);` | Returns the cosine of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |
| exp | `y = exp(x);` | Computes the exponential function of the argument, which is x. The return type and the argument are doubles. |
| fmod | `y = fmod(x, z);` | Returns, as a double, the remainder of the first argument divided by the second argument. Works like the modulus operator, but the arguments are doubles. (The modulus operator only works with integers.) Take care not to pass zero as the second argument. Doing so would cause division by zero. |
| log | `y = log(x);` | Returns the natural logarithm of the argument. The return type and the argument are doubles. |
| log10 | `y = log10(x);` | Returns the base-10 logarithm of the argument. The return type and the argument are doubles. |
| sin | `y = sin(x);` | Returns the sine of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |
| sqrt | `y = sqrt(x);` | Returns the square root of the argument. The return type and the argument are doubles. |
| tan | `y = tan(x);` | Returns the tangent of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |

Each of these functions is as simple to use as the pow function. The following program segment demonstrates the sqrt function, which returns the square root of a number:

```
cout << "Enter a number: ";
cin >> num;
s = sqrt(num);
cout << "The square root of " << num << " is " << s << endl;
```

Here is the output of the program segment, with 25 as the number entered by the user:

```
Enter a number: 25
The square root of 25 is 5
```

Program 24 shows the sqrt function being used to find the hypotenuse of a right triangle. The program uses the following formula, taken from the Pythagorean theorem:

c = √a² + b²

In the formula, c is the length of the hypotenuse, and a and b are the lengths of the other sides of the triangle.

## Program 24

```
// This program asks for the lengths of the two sides of a
// right triangle. The length of the hypotenuse is then
// calculated and displayed.
#include <iostream>
#include <iomanip> // For setprecision
#include <cmath> // For the sqrt and pow functions
using namespace std;

int main()
{
   double a, b, c;

   cout << "Enter the length of side a: ";
   cin >> a;
   cout << "Enter the length of side b: ";
   cin >> b;
   c = sqrt(pow(a, 2.0) + pow(b, 2.0));
   cout << "The length of the hypotenuse is ";
   cout << setprecision(2) << c << endl;
   return 0;
}
```

## Program Output with Example Input Shown In Bold

Enter the length of side a: 5.0 [Enter]
Enter the length of side b: 12.0 [Enter]
The length of the hypotenuse is 13

The following statement, taken from Program 24, calculates the square root of the sum of the squares of the triangle's two sides:

```
c = sqrt(pow(a, 2.0) + pow(b, 2.0));
```

Notice that the following mathematical expression is used as the sqrt function's argument:

```
pow(a, 2.0) + pow(b, 2.0)
```

This expression calls the pow function twice: once to calculate the square of a and again to calculate the square of b. These two squares are then added together, and the sum is sent to the sqrt function.

## Random Numbers

Random numbers are useful for lots of different programming tasks. The following are just a few examples:

- Random numbers are commonly used in games. For example, computer games that let the player roll dice use random numbers to represent the values of the dice. Programs that show cards being drawn from a shuffled deck use random numbers to represent the face values of the cards.
