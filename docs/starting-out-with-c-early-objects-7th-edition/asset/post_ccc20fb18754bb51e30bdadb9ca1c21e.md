

```cpp
/* perimeter
 * This function returns the circle radius
 * input by the user.
 * double argument returns number
 */
double perimeter()
{
    double rad;

    cout << "Enter the radius of the circle: ";
    cin >> rad;
    return rad;
}
```

```cpp
/* square
 * This function returns the square of the
 * double argument sent to it.
 * double argument returns number
 */
double square(double number)
{
    return number * number;
}
```

### Program Output with Example Input Shows in Bold

This program calculates the area of a circle.
Enter the radius of the circle: 10[Enter]
The area is 314.16

First, look at the perimeter function which is defined in lines 37 through 44. Notice that there is nothing inside the parentheses of the function header on line 37. This means the function has no parameters, so no arguments are sent to it when it is called. The purpose of this function is to get the circle radius from the user. In line 41 the function declares a local variable, rad. Line 41 displays a prompt and line 42 accepts the user's input for the circle's radius, which is stored in the rad variable. In line 43 the value of the rad variable is returned. The perimeter function is called in line 22 of the main function. When the value is returned from the perimeter function it is assigned to the radius variable.

Next look at the square function, which is defined in lines 51 through 54. When the function is called, a double argument is passed to it. The function stores the argument in its number parameter. The return statement in line 53 returns the value of the expression number * number, which is the square of the value in the number parameter. The square function is called in line 25 of the main function, with the value of radius passed as an argument. The square function will return the square of the radius variable, and that value will be used in the mathematical expression that computes the area.

Assuming the user has entered 10 as the radius, and this value is passed as an argument to the square function, the square function will return the value 100. Figure 6-12 illustrates how the value 100 is passed back to be used in the mathematical expression.

### Figure 6-12

![](img/c9f24889fd2f47832bbfd58a740f2229_561_0.png)

Functions can return values of any type. Both the getRadius and square functions in Program 6-12 return a double. The sum function you saw in Program 6-11 returned an int. When a statement calls a function that returns a value, the calling statement must handle the return value. For example, if you assign the return value of the square function to a variable, the variable should be a double. If the return value of the function has a fractional portion and you assign it to an int variable, the value will be truncated.

## 6.8 Returning a Boolean Value

### CONCEPT: Functions may return true or false values.

Frequently there is a need for a function that tests an argument and returns a true or false value indicating whether or not a condition is satisfied. Such a function would return a bool value. For example, the isValid function shown below accepts an int argument and returns true if the argument is within the range of 1 through 100, or false otherwise.

```cpp
bool isValid(int number)
{
    bool status;
    if (number >= 1 && number <= 100)
        status = true;
    else
        status = false;
    return status;
}
```

The following code shows an if/else statement that makes a call to the function:

```cpp
int value = 50;
if (isValid(value))
    cout << "The value is within range.\n";
else
    cout << "The value is out of range.\n";
```

Because value equals 20, this code will display the message “The value is within range.” when it executes.

Program 6-12 shows another example of a function whose return type is bool. This program has a function named isEven which returns true if its argument is an even number. Otherwise, the function returns false.

```cpp
// this program uses a function that returns true or false.
// Include iostream
#include <iostream>
using namespace std;

// Function prototype
bool isEven(int);

// int main()
int main()
{
   int val; // holds the value to be tested

   // Get a number from the user.
   cout << "Enter an integer and I will tell you ";
   cout << "if it is even or odd. ";
   cin >> val;

   // Indicate whether it is even or odd
   if (isEven(val))
      cout << val << " is even.\n";
   else
      cout << val << " is odd.\n";
   return 0;
}

//************************************************************
// Definition of function isEven. *****************************
// This Boolean function tests if the integer argument ******
// it receives is even or odd. It returns true if the ******
// argument is even and false if it is odd. ******************
//************************************************************
bool isEven(int number)
{
   if (number % 2 == 0)
      return true; // The number is even if there's no remainder
   else
      return false; // Otherwise, the number is odd
}
```

### Program Output with Example Input Shown in Bold

```
Enter an integer and it will tell you if it is even or odd: 5[Enter]
5 is odd.
```

Notice how the isEven function is called in line 18 with the following statement:

```
if (isEven(val))
```

Recall from Chapter 4 that this is asking if the function call isEven(val) returned the value true.

When the `if` statement executes, `answer` is called with `val` as its argument. If `val` is even, `answer` returns `true`, otherwise it returns `false`.

Notice also how the `isEven` function that begins on line 31 uses an `if` statement to return either the value `true` or the value `false`. There are several other ways this function could have been written. Let's compare three different ways to write it.

```cpp
// Program 6-11 code
bool isEven(int number)
{
    if (number % 2 == 0)
        return true;
    else
        return false;
}
```

```cpp
// Version 2
bool isEven(int number)
{
    bool status;
    if (number % 2 == 0)
        status = true;
    else
        status = false;
    return status;
}
```

```cpp
// Version 3
bool isEven(int number)
{
    bool status;
    if (number % 2 == 0)
        status = true;
    else
        status = false;
    return status;
}
```

Although the code used in Program 6-13 is short and clear, it has two different return statements. Many instructors prefer that a value-returning function have only a single return statement, placed at the end of the function. Versions 2 and 3 do this. Your instructor will let you know which method you should use.

### Checkpoint

- 6.11 How many return values may a function have?
- 6.12 Write a header for a function named stats. The function should return a double and have two double parameters: x and y.
- 6.13 Write a header for a function named days. The function should return an int and have three int parameters: years, months, and
- Write a header for a function named getkey. The function should return a char and use no parameters.
- Write a header for a function named lightyears. The function should return a long and have one long parameter, miles.

## 6.9 Using Functions in a Menu-Driven Program

### CONCEPT: Functions are ideal for use in menu-driven programs. When the user selects an item from a menu, the program can call the appropriate function.

In Chapters 4 and 5 you saw a menu-driven program that calculated the charges for a health club membership. Program 6-16 is an improved modular version of that program.

Program 6-14

```cpp
// this is a modular, menu-driven program that computes
// health club membership fees.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

// Function prototypes
void displayMenu();
void showFees(memberType category, double rate, int months);

int main()
{
  // Constants for monthly membership rates
  const double ADULT_RATE = 40.00,
               CHILD_RATE = 20.00,
              SENIOR_RATE = 30.00;
  int choice,      // Holds the user's menu choice
      months;      // Number of months being paid

  // Set numeric output formatting
  cout << fixed << showpoint << setprecision(2);

  do
  {
    displayMenu();
    choice = getChoice(); // Assign choice the value returned
                      // by the getChoice function
    if (choice != 4)      // If the user does not want to quit, proceed
    {
      cout << "For how many months? ";
      cin >> months;
    }

```

