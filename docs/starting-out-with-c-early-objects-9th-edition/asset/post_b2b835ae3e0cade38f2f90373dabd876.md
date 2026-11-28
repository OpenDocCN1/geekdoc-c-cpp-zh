
## Program 11-17

```cpp
// This program demonstrates the use of
// the for_each algorithm function.
#include <iostream>
#include <algorithm>
#include <vector>
using namespace std;

class PrintSquare
{
public:
   void operator()(int a) { cout << a * a << " "; }
};

int main()
{
   vector<int> vec{ 1, 2, 3, 4, 5, 6 };

   // print square of each element in the array
   for_each(begin(vec), end(vec), PrintSquare());

   cout << endl;
   return 0;
}
```

## Program Output

1 4 9 16 25 36

## Functional Classes in the C++ Library

Function objects are so useful that the C++ library defines a number of classes that can be instantiated to create function objects you can use in your program. The use of these classes requires the inclusion of the `<functional>` header file. Table 11-2 lists those that can be used to compare objects, but you can find information on many more in various resources online.

## Table 11-2 Library Function Objects

| Function Object | Description |
|---|---|
| less<T> | less<T>()( T a, T b ) is true if and only if a < b |
| less_equal<T> | less_equal<T>()( T a, T b ) is true if and only if a <= b |
| greater<T> | greater<T>()( T a, T b ) is true if and only if a > b |
| greater_equal<T> | greater_equal<T>()( T a, T b ) is true if and only if a >= b |

Program 11-18 shows how to use a greater<T> object to sort arrays of doubles and arrays of strings in descending order.

## Program 11-18

```cpp
// This program demonstrates the use of the library function
// object greater<T> to sort arrays in descending order.
#include <algorithm>
#include <functional>
#include <iostream>
#include <string>
using namespace std;
int main()
{
   double d_values[]{ 12.5, 78.2, 8.34, 48.0, -7.5 };
   string words[]{ "the", "quick", "brown", "fox", "jumps",
                   "over", "the", "lazy", "dog" };
   // Display array of numbers
   cout << "Original array of numbers:\n";
   for (auto x : d_values) { cout << x << " "; }
   cout << endl;
   // Sort array of numbers and display
   sort(begin(d_values), end(d_values), greater<double>());
   cout << "Number array in descending order:\n";
   for (auto x : d_values) { cout << x << " "; }
   cout << endl;
   // Display array of words
   cout << "Original array of words:\n";
   for (auto x : words) { cout << x << " "; }
   cout << endl;
   // Sort array of words and display
   sort(begin(words), end(words), greater<string>());
   cout << "Number array in descending order:\n";
   for (auto x : words) { cout << x << " "; }
   cout << endl;
   return 0;
}
```

## Program Output

Original array of numbers:
12.5 78.2 8.34 48 -7.5
Number array in descending order:
78.2 48 12.5 8.34 -7.5
Original array of words:
the quick brown fox jumps over the lazy dog
Number array in descending order:
the the quick over lazy jumps fox dog brown

## Lambda Expressions

A *lambda expression* is a compact way of creating a function object from a class whose only member is the function call operator. The lambda expression does away with the class declaration and uses a streamlined notation for expressing the logic of the function call operator. For example, the lambda expression for a function object that computes the sum of two integers is

```cpp
[ ](int a, int b) { return x + y; }
```

and the lambda expression for a function object that determines whether an integer is even is

```cpp
[ ](int a) { return a % 2 == 0; }
```

As another example, the lambda expression that takes an integer as input and prints the square of that integer is written like this:

```cpp
[ ](int a) { cout << a * a << " "; }
```

The lambda expressions shown above are basically function definitions in which the name and return type of the function has been replaced with the empty pair of brackets [ ]. More generally, a lambda expression has the form

```
[capture clause](parameter list) { function body }
```

The *capture clause* is a list of variables in the scope of the lambda expression that can be accessed from the lambda's function body. This is akin to a regular function definition listing all the global variables that it accesses. The lambdas we use in this book will not use capture clauses, so we do not discuss the concept any further.

A lambda expression is called by placing a list of actual parameters right after it. For example, the following code fragment prints 7, the sum of the variables x and y.

```cpp
int x = 2;
int y = 5;
cout << [](int a, int b) {return a + b;}(x, y);
```

The following code fragment sorts an array in descending order in the manner of Program 11-18. However, it uses a lambda expression in place of the greater<double> function object as the third argument to the sort function.

```cpp
double d_values[]{ 12.7, 45.9, 6.9 };
// Sort the array in descending order
sort( begin(d_values), end(d_values),
      [](auto a, auto b) {return a > b;}
);
// Print the array
for (auto x : d_values)
{
    cout << x << " ";
}
```

Because lambda expressions are function objects, you can assign a lambda to a variable of a suitable type and call it through the variable's name. For example, you can assign a name to a lambda expression like this:

```cpp
auto compare = [](auto a, auto b) {return a > b;};
```

Doing this breaks up your code into smaller chunks and makes it more readable. Here is the above code fragment rewritten to refer to a variable whose value is a lambda expression:

```cpp
double d_values[]{ 12.7, 45.9, 6.9 };
// Lambda expression
auto compare = [](auto a, auto b) { return a > b; };
// Sort the array in descending order
sort(begin(d_values), end(d_values), compare);
// Print the array
for (auto x : d_values)
{
    cout << x << " ";
}
```

## Checkpoint

- 11.31 What is an rvalue reference?
- 11.32 How is the type declaration of an rvalue reference distinguished from that of an lvalue reference?
- 11.33 What is the difference between a move assignment and a copy assignment?
- 11.34 What is a function object?
- 11.35 Which operator must be overloaded in a class before the class can be used to create function objects?
- 11.36 What is a lambda expression?

## 11.9 Type Conversion Operators

CONCEPT: Special operator functions may be written to convert a class object to any other type.

As you’ve already seen, operator functions allow classes to work more like built-in data types. Another capability that operator functions can give classes is automatic type conversion.

Data type conversion happens “behind the scenes” with the built-in data types. For instance, suppose a program uses the following variables:

```cpp
int i;
double d;
```

The following statement automatically converts the value in i to a double and stores it in d:

```cpp
d = i;
```

Likewise, the following statement converts the value in d to an integer (truncating the fractional part) and stores it in i:

```cpp
i = d;
```

The same functionality can also be given to class objects. For example, assuming distance is a Length object and d is a double, the following statement would conveniently store distance into a floating-point number stored in d, if Length is properly written:

```cpp
d = distance;
```

To be able to use a statement such as this, an operator function must be written to perform the conversion. Here is an operator function for converting a Length object to a double:

```cpp
Length::operator double() const
{
   return len_inches / 12 + (len_inches % 12) / 12.0;
}
```

This function computes the real decimal equivalent of a length measurement in feet. For example, a measurement of 4 feet 6 inches would be converted to the real number 4.5.

> NOTE: No return type is specified in the function header because the return type is inferred from the name of the operator function. Also, because the function is a member function, it operates on the calling object and requires no other parameters.

Program 11-19 demonstrates a modified version of the Length class with both a double and an int conversion operator. The int operator simply returns the number of inches of the Length object.

## Contents of Length2.h

```cpp
#ifndef _LENGTH2_H
#define _LENGTH2_H
#include <iostream>
using namespace std;

class Length
{
   private:
      int len_inches;
   public:
      Length(int feet, int inches)
      {
         setLength(feet, inches);
      }
      Length(int inches){ len_inches = inches; }
      int getFeet() const { return len_inches / 12; }
      int getInches() const { return len_inches % 12; }
      void setLength(int feet, int inches)
      {
         len_inches = 12 * feet + inches;
      }
      // Type conversion operators
      operator double() const;
      operator int() const { return len_inches; }
      // Overloaded stream output operator
      friend ostream &operator<<(ostream &out, Length a);
   };
#endif
