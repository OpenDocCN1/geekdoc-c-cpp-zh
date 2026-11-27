
## Calling a Value-Returning Function

Program 6-12 shows an example of how to call the sum function.

```
// This program uses a function that returns a value.
#include <iostream>
using namespace std;

// Function prototype
int sum(int, int);

int main()
{
   int value1 = 20,   // The first value
       value2 = 40,   // The second value
       total;         // To hold the total

   // Call the sum function, passing the contents of
   // value1 and value2 as arguments. Assign the return
   // value to the total variable.
   total = sum(value1, value2);

   // Display the sum of the values.
   cout << "The sum of " << value1 << " and "
        << value2 << " is " << total << endl;

   return 0;
}

/**************************************************************
 * Definition of function sum. This function returns            *
 * the sum of its two parameters.                               *
 ****************************************************************/
int sum(int num1, int num2)
{
   return num1 + num2;
}
```

## Program Output

The sum of 20 and 40 is 60

Here is the statement in line 17 that calls the sum function, passing value1 and value2 as arguments.

```
total = sum(value1, value2);
```

This statement assigns the value returned by the sum function to the total variable. In this case, the function will return 60. Figure 6-11 shows how the arguments are passed into the function and how a value is passed back from the function.

## Figure 6-11

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_350_0.png)

When you call a value-returning function, you usually want to do something meaningful with the value it returns. Program 6-12 shows a function's return value being assigned to a variable. This is commonly how return values are used, but you can do many other things with them. For example, the following code shows a mathematical expression that uses a call to the sum function:

```
int x = 10, y = 15;
double average;
average = sum(x, y) / 2.0;
```

In the last statement, the sum function is called with x and y as its arguments. The function's return value, which is 25, is divided by 2.0. The result, 12.5, is assigned to average. Here is another example:

```
int x = 10, y = 15;
cout << "The sum is " << sum(x, y) << endl;
```

This code sends the sum function's return value to cout so it can be displayed on the screen. The message “The sum is 25” will be displayed.

Remember, a value-returning function returns a value of a specific data type. You can use the function's return value anywhere that you can use a regular value of the same data type. This means that anywhere an int value can be used, a call to an int value-returning function can be used. Likewise, anywhere a double value can be used, a call to a double value-returning function can be used. The same is true for all other data types.

Let's look at another example. Program 6-13, which calculates the area of a circle, has two functions in addition to main. One of the functions is named square, and it returns the square of any number passed to it as an argument. The square function is called in a mathematical statement. The program also has a function named getRadius, which prompts the user to enter the circle's radius. The value entered by the user is returned from the function.

## Program 6-13

```
1 // This program demonstrates two value-returning functions.
2 // The square function is called in a mathematical statement.
3
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 //Function prototypes
9 double getRadius();
10 double square(double);
11
12 int main()
13 {
14     const double PI = 3.14159; // Constant for pi
15     double radius; // To hold the circle's radius
16     double area; // To hold the circle's area
17
18     // Set the numeric output formatting.
19     cout << fixed << showpoint << setprecision(2);
20
21     // Get the radius of the circle.
22     cout << "This program calculates the area of ";
23     cout << "a circle.\n";
24     radius = getRadius();
25
26     // Calculate the area of the circle.
27     area = PI * square(radius);
28
29     // Display the area.
30     cout << "The area is " << area << endl;
31     return 0;
32 }
33
34 //************************************************************
35 // Definition of function getRadius.
36 // This function asks the user to enter the radius of
37 // the circle and then returns that number as a double.
38 //************************************************************
39
40 double getRadius()
41 {
42     double rad;
43
44     cout << "Enter the radius of the circle: ";
45     cin >> rad;
46     return rad;
47 }
48
49 //************************************************************
50 // Definition of function square.
51 // This function accepts a double argument and returns *
52 // the square of the argument as a double.
53 //************************************************************
54
55 double square(double number)
56 {
57     return number * number;
58 }
```

### Program Output with Example Input Shown in Bold

This program calculates the area of a circle.
Enter the radius of the circle: 10 [Enter]
The area is 314.16

First, look at the getRadius function defined in lines 39 through 46. The purpose of the function is to prompt the user to enter the radius of a circle. In line 41 the function defines a local variable, rad. Lines 43 and 44 prompt the user to enter the circle's radius, which is stored in the rad variable. In line 45 the value of the rad value is returned. The getRadius function is called in the main function, in line 23. The value that is returned from the function is assigned to the radius variable.

Next look at the square function, which is defined in lines 54 through 57. When the function is called, a double argument is passed to it. The function stores the argument in the number parameter. The return statement in line 56 returns the value of the expression number * number, which is the square of the number parameter. The square function is called in the main function, in line 26, with the value of radius passed as an argument. The function will return the square of the radius variable, and that value will be used in the mathematical expression.

Assuming the user has entered 10 as the radius, and this value is passed as an argument to the square function, the square function will return the value 100. Figure 6-12 illustrates how the value 100 is passed back to the mathematical expression in line 26. The value 100 will then be used in the mathematical expression.

## Figure 6-12

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_352_0.png)

Functions can return values of any type. Both the getRadius and square functions in Program 6-13 return a double. The sum function you saw in Program 6-12 returned an int. When a statement calls a value-returning function, it should properly handle the return value. For example, if you assign the return value of the square function to a variable, the variable should be a double. If the return value of the function has a fractional portion and you assign it to an int variable, the value will be truncated.

## In the Spotlight: Using Functions

Your friend Michael runs a catering company. Some of the ingredients that his recipes require are measured in cups. When he goes to the grocery store to buy those ingredients, however, they are sold only by the fluid ounce. He has asked you to write a simple program that converts cups to fluid ounces.

You design the following algorithm:

- 1. Display an introductory screen that explains what the program does.
- 2. Get the number of cups.
- 3. Convert the number of cups to fluid ounces and display the result.

This algorithm lists the top level of tasks that the program needs to perform, and becomes the basis of the program’s main function. The hierarchy chart shown in Figure 6-13 shows how the program will broken down into functions.

## Figure 6-13 Hierarchy chart for the program

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_353_0.png)

As shown in the hierarchy chart, the main function will call three other functions. Here are summaries of those functions:

- showIntro—This function will display a message on the screen that explains what the program does.
- getCups—This function will prompt the user to enter the number of cups and then will return that value as a double.
- cupsToOunces—This function will accept the number of cups as an argument and then return an equivalent value of fluid ounces as a double.

Program 6-14 shows the code for the program.
