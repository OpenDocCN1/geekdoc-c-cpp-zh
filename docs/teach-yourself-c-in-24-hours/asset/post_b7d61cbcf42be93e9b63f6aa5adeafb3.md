
The reason they are not the same is because they are created in a different scope. The scope of a variable is the portion of the program in which a variable exists. Scope determines how long a variable is available to your program and where it can be accessed. Variables declared within a block have the scope of that block. When the block ends with an ending } bracket, the variable becomes unavailable.

You can declare variables within any block, such as an if conditional statement or a function.

## Global Variables

Variables can be defined outside of all functions in a C++ program, including the main() function. These are called global variables because they are available everywhere in the program.

Variables defined outside of any function have global scope and thus are available from any function in the program, including main().

The Global program in Listing 5.3 is a revised version of Temperature that makes use of global variables.

### LISTING 5.3 The Full Text of Global.cpp

```
1: #include <iostream>
2:
3: void convert();
4:
5: float fahrenheit;
6: float celsius;
7:
8: int main()
9: {
10:
11:     std::cout << "Please enter the temperature in Fahrenheit: ";
12:     std::cin >> fahrenheit;
13:     convert();
14:     std::cout << "\nHere's the temperature in Celsius: ";
15:     std::cout << celsius << "\n";
16:     return 0;
17: }
18:
19: // function to convert Fahrenheit to Celsius
20: void convert()
21: {
22:     celsius = ((fahrenheit - 32) * 5) / 9;
23: }
```

When compiled and run, this program performs exactly like the Temperature program, despite the fact that the code has several significant differences.

The float variables fahrenheit and celsius are declared in lines 5-6, outside the main() function and convert() function. This makes them global variables that can be used anywhere without regard to scope.

Because the variables are global, the convert() function takes no parameters and uses the global fahrenheit to convert a Celsius value. The function also returns no value, using void as its return type, because it stores the converted temperature in the global celsius.

Although global variables might seem useful in this example, the practice is asking for trouble in more complex programs that you create. Global variables are avoided because they lend themselves to errors that are difficult to find. A value of a global variable can be changed on any statement in the program, so if there's an error you must check line by line until the error is found.

One of the advantages of variable scope is that it limits the section of a program that must be checked when a variable either contains a value you weren't expecting or has been used improperly.

The Global program is the only one in this book that makes use of global variables.

## Function Parameters

A function receives information in the form of function parameters. There can be more than one parameters as long as they are separated by commas, or a function can be called with no parameters at all. The parameters sent to a function don't have to be of the same data type. A function can be called with an integer, two longs, and a character as parameters, for instance.

Any valid C++ expression can be a function parameters, including constants, mathematical and logical expressions, and other functions that return a value.

The parameters passed to a function are local variables within that function, even if they have the same name as variables within the scope of the statement calling the function.

Consider the following sample code, which appears to swap the values of two variables:

```
int x = 4, y = 13;
swap(x, y);

void swap(int x, int y) {
    int temp = x;
    int x = y;
    int y = temp;
}
```

Contrary to what you might expect, the swap() function does not swap the variable values so that x equals 13 and y equals 4. Instead, the variables keep their original values. The reason is that the parameters received by the swap() function are local variables within that function. Changing their values does not affect the variables with the same name that were created right before swap() was called.

Changes made to function parameters do not affect the values in the calling function. This is called passing by value because values are passed to the function and a local copy is made of each parameter. These local copies are treated just as any other local variables.

The swap() function swaps the local variables received by the function as parameters, leaving the variables used to call swap() unchanged.

Because variables are passed by value to functions, the swap() function does not work.

Beginning in Hour 10, “Creating Pointers,” you’ll learn several alternatives to passing by value that enable functions to change variables passed to them.

## Returning Values from Functions

Functions return a value or void, a data type that represents a nonvalue in C++.

To return a value from a function, the keyword return is followed by the value to return. The value can be a literal, a variable, or an expression, because all expressions produce a value. Here are some examples:

```
return 5;
return (x > 5);
return (convert(fahrenheit));
```

These are all permitted return statements, assuming that convert() returns a value. The value returned in the second statement is false if x is less than or equal to 5, true otherwise.

When a return statement is executed, program execution returns immediately to the statement that called the function. Any statements following return are not executed.

It is permissible to have more than one return statement in a function. This is demonstrated by the LeapYear program in Listing 5.4.

### LISTING 5.4 The Full Text of LeapYear.cpp

```
1: #include <iostream>
2:
3: bool isLeapYear(int year);
int main()
{
  int input;
  std::cout << "Enter a year: ";
  std::cin >> input;
  if (isLeapYear(input))
  {
    std::cout << input << " is a leap year\n";
  }
  else
  {
    std::cout << input << " is not a leap year\n";
  }
  return 0;
}

bool isLeapYear(int year)
{
  if (year % 4 == 0)
  {
    if (year % 100 == 0)
    {
      if (year % 400 == 0)
      {
        return true;
      }
      else
      {
        return false;
      }
    }
    else
    {
      return true;
    }
  }
  else
  {
    return false;
  }
}
```

The LeapYear program determines whether a year is a leap year. Here's the output from four successive runs with different user input:

```
Enter a year: 2010
2010 is not a leap year
Enter a year: 2012
2012 is a leap year
```

```
Enter a year: 2100
2100 is not a leap year
```

```
Enter a year: 2000
2000 is a leap year
```

Leap years, which have 366 days rather than 365, follow three rules:

- If the year is divisible by 4, it is a leap year,
- Unless the year is also divisible by 100, in which case it is not a leap year,
- Unless the year is divisible by 400, and it's a leap year after all.

The isLeapYear() function in lines 21–45 uses several if and else statements to carry out these rules. The function returns the bool value true if a year is a leap year and false otherwise. The function takes an integer argument, the year to check.

There are four different return statements in the function, each of which ends the execution of the function in a different circumstance. Unlike other functions, the last line is not a return statement.

## Default Function Parameters

When a function is declared in a prototype to receive one or more parameters, the function only can be called with arguments of the proper data types. Consider a function that takes one integer:

```
bool isLeapYear(int year);
```

The isLeapYear() function must take an integer as the parameter, a requirement the compiler will check. Calling a function with a missing or invalid value causes a compiler error.

There's one exception to this rule: If the function prototype declares a default value for a parameter, the function can be called without that parameter. The default value is used whenever the parameter is omitted. Here's a revised prototype of isLeapYear() that includes a default year:

```
bool isLeapYear(int year = 2011);
```

If the isLeapYear() function is called without specifying a year, the default of 2011 is used.

A function's definition does not change when default parameter are declared in the prototype.

When a function has more than one parameter, default values are assigned based on the order of the parameters. Any parameter can be assigned a default value, with one important restriction: If a parameter does not have a default value, no previous parameter may have a default value.
