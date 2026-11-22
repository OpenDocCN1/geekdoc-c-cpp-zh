
## Program 11

```
// This program uses a function to perform division. If division
// by zero is detected, the function returns.
#include <iostream>
using namespace std;

// Function prototype.
void divide(double, double);

int main()
{
   double num1, num2;

   cout << "Enter two numbers and I will divide the first\n";
   cout << "number by the second number: ";
   cin >> num1 >> num2;
   divide(num1, num2);
   return 0;
}
```

```
//**********************************************************************
// Definition of function divide. *
// Uses two parameters: arg1 and arg2. The function divides arg1 *
// by arg2 and shows the result. If arg2 is zero, however, the *
// function returns. *
//**********************************************************************
void divide(double arg1, double arg2)
{
   if (arg2 == 0.0)
   {
      cout << "Sorry, I cannot divide by zero.\n";
      return;
   }
   cout << "The quotient is " << (arg1 / arg2) << endl;
}
```

### Program Output with Example Input Shown In Bold

Enter two numbers and I will divide the first
number by the second number: **12 0** [Enter]
Sorry, I cannot divide by zero.

In the example running of the program, the user entered 12 and 0 as input. In line 16 the divide function was called, passing 12 into the arg1 parameter and 0 into the arg2 parameter. Inside the divide function, the if statement in line 29 executes. Because arg2 is equal to 0.0, the code in lines 31 and 32 executes. When the return statement in line 32 executes, the divide function immediately ends. This means the cout statement in line 34 does not execute. The program resumes at line 17 in the main function.

## Returning a Value from a Function

**CONCEPT:** A function may send a value back to the part of the program that called the function.

You've seen that data may be passed into a function by way of parameter variables. Data may also be returned from a function, back to the statement that called it. Functions that return a value are appropriately known as _value-returning functions_.

The pow function, which you have already seen, is an example of a value-returning function. Here is an example:

```
double x;
x = pow(4.0, 2.0);
```

The second line in this code calls the pow function, passing 4.0 and 2.0 as arguments. The function calculates the value of 4.0 raised to the power of 2.0 and returns that value. The value, which is 16.0, is assigned to the x variable by the = operator.

Although several arguments may be passed into a function, only one value may be returned from it. Think of a function as having multiple communication channels for receiving data (parameters), but only one channel for sending data (the return value). This is illustrated in Figure 9.

### Figure 9

![](img/ea048bc65e8ee21d98a0fbb890f80641_329_0.png)

> **NOTE:** It is possible to return multiple values from a function, but they must be “packaged” in such a way that they are treated as a single value.

### Defining a Value-Returning Function

When you are writing a value-returning function, you must decide what type of value the function will return. This is because you must specify the data type of the return value in the function header, and in the function prototype. Recall that a void function, which does not return a value, uses the key word void as its return type in the function header. A value-returning function will use int, double, bool, or any other valid data type in its header. Here is an example of a function that returns an int value:

```
int sum(int num1, int num2)
{
   int result;
   result = num1 + num2;
   return result;
}
```

The name of this function is sum. Notice in the function header that the return type is int, as illustrated in Figure 10.

![](img/ea048bc65e8ee21d98a0fbb890f80641_330_0.png)

This code defines a function named sum that accepts two int arguments. The arguments are passed into the parameter variables num1 and num2. Inside the function, a variable, result, is defined. Variables that are defined inside a function are called local variables. After the variable definition, the parameter variables num1 and num2 are added, and their sum is assigned to the result variable. The last statement in the function is

```
return result;
```

This statement causes the function to end, and it sends the value of the result variable back to the statement that called the function. A value-returning function must have a return statement written in the following general format:

```
return expression;
```

In the general format, expression is the value to be returned. It can be any expression that has a value, such as a variable, literal, or mathematical expression. The value of the expression is converted to the data type that the function returns and is sent back to the statement that called the function. In this case, the sum function returns the value in the result variable.

However, we could have eliminated the result variable and returned the expression num1 + num2, as shown in the following code:

```
int sum(int num1, int num2)
{
   return num1 + num2;
}
```

When writing the prototype for a value-returning function, follow the same conventions that we have covered earlier. Here is the prototype for the sum function:

```
int sum(int, int);
```

## Calling a Value-Returning Function

### Program 12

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

//**************************************************************
// Definition of function sum. This function returns *
// the sum of its two parameters. *
//**************************************************************
int sum(int num1, int num2)
{
   return num1 + num2;
}
```

### Program Output

The sum of 20 and 40 is 60

Here is the statement in line 17 that calls the sum function, passing value1 and value2 as arguments.

```
total = sum(value1, value2);
```

This statement assigns the value returned by the sum function to the total variable. In this case, the function will return 60. Figure 11 shows how the arguments are passed into the function and how a value is passed back from the function.

![](img/ea048bc65e8ee21d98a0fbb890f80641_332_0.png)

When you call a value-returning function, you usually want to do something meaningful with the value it returns. Program 12 shows a function's return value being assigned to a variable. This is commonly how return values are used, but you can do many other things with them. For example, the following code shows a mathematical expression that uses a call to the sum function:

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

This code sends the sum function's return value to cout so it can be displayed on the screen. The message "The sum is 25" will be displayed.

Remember, a value-returning function returns a value of a specific data type. You can use the function's return value anywhere that you can use a regular value of the same data type. This means that anywhere an int value can be used, a call to an int value-returning function can be used. Likewise, anywhere a double value can be used, a call to a double value-returning function can be used. The same is true for all other data types.

Let's look at another example. Program 13, which calculates the area of a circle, has two functions in addition to main. One of the functions is named square, and it returns the square of any number passed to it as an argument. The square function is called in a mathematical statement. The program also has a function named getRadius, which prompts the user to enter the circle's radius. The value entered by the user is returned from the function.

### Program 13

```
// This program demonstrates two value-returning functions.
// The square function is called in a mathematical statement.

#include <iostream>
#include <iomanip>
using namespace std;
```
