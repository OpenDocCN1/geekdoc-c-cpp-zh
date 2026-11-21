
## DISPLAY 4.18 Overloading a Function Name

```cpp
//Determines whether a round pizza or a rectangular pizza is the best buy.
#include <iostream>

double unitprice(int diameter, double price);
//Returns the price per square inch of a round pizza.
//The formal parameter named diameter is the diameter of the pizza.
//In inches. The formal parameter named price is the price of the pizza.

double unitprice(int length, int width, double price);
//Returns the price per square inch of a rectangular pizza
//with dimensions length by width inches.
//The formal parameter price is the price of the pizza.

int main( )
{
    using namespace std;
    int diameter, length, width;
    double price_round, unit_price_round,
    price_rectangular, unitprice_rectangular;

    cout << "Welcome to the Pizza Consumers Union.\n";
    cout << "Enter the diameter in inches"
    << " of a round pizza: ";
    cin >> diameter;
    cout << "Enter the price of a round pizza: $";
    cin >> price_round;
    cout << "Enter length and width in inches\n"
    << "of a rectangular pizza: ";
    cin >> length >> width;
    cout << "Enter the price of a rectangular pizza: $";
    cin >> price_rectangular;

    unitprice_rectangular =
    unitprice(length, width, price_rectangular);
    unit_price_round = unitprice(diameter, price_round);

    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(2);

    cout << endl
    << "Round pizza: Diameter = "
    << diameter << " inches\n"
    << "Price = $" << price_round
    << " Per square inch = $" << unit_price_round
    << endl
    << "Rectangular pizza: Length = "
    << length << " inches\n"
    << "Rectangular pizza: Width = "
    << width << " inches\n"
    << "Price = $" << price_rectangular
    << " Per square inch = $" << unitprice_rectangular
    << endl;
    if (unit_price_round < unitprice_rectangular)
        cout << "The round one is the better buy.\n";
    else
        cout << "The rectangular one is the better buy.\n";
    cout << "Buon Appetito!\n";
    return 0;
}

double unitprice(int diameter, double price)
{
    const double PI = 3.14159;
    double radius, area;
    radius = diameter/static_cast<double>(2);
    area = PI * radius * radius;
    return (price/area);
}

double unitprice(int length, int width, double price)
{
    double area = length * width;
    return (price/area);
}
```

### Sample Dialogue

Welcome to the Pizza Consumers Union.
Enter the diameter in inches of a round pizza: 10
Enter the price of a round pizza: $8.50
Enter length and width in inches of a rectangular pizza: 6 4
Enter the price of a rectangular pizza: $7.55
Round pizza: Diameter = 10 inches
Price = $8.50 Per square inch = $0.11
Rectangular pizza: Length = 6 inches
Rectangular pizza: Width = 4 inches
Price = $7.55 Per square inch = $0.31
The round one is the better buy.
Buon Appetito!

## Automatic Type Conversion

Suppose that the following function definition occurs in your program and that you have not overloaded the function name mpg (so this is the only definition of a function called mpg).

```cpp
double mpg(double miles, double gallons)
//Returns miles per gallon.
{
    return (miles/gallons);
}
```

If you call the function mpg with arguments of type int, then C++ will automatically convert any argument of type int to a value of type double. Hence, the following will output 22.5 miles per gallon to the screen:

```cpp
cout << mpg(45, 2) << " miles per gallon";
```

C++ converts the 45 to 45.0 and the 2 to 2.0, then performs the division 45.0/2.0 to obtain the value returned, which is 22.5.

If a function requires an argument of type double and you give it an argument of type int, C++ will automatically convert the int argument to a value of type double. This is so useful and natural that we hardly give it a thought. However, overloading can interfere with this automatic type conversion. Let's look at an example.

### Interaction of overloading and type conversion

Now, suppose you had (foolishly) overloaded the function name mpg so that your program also contained the following definition of mpg (as well as the previous one):

```cpp
int mpg(int goals, int misses)
//Returns the Measure of Perfect Goals
//which is computed as (goals - misses).
{
    return (goals - misses);
}
```

In a program that contains both of these definitions for the function name mpg, the following will (unfortunately) output 43 miles per gallon (since 43 is 45 - 2):

```cpp
cout << mpg(45, 2) << " miles per gallon";
```

When C++ sees the function call mpg(45, 2), which has two arguments of type int, C++ first looks for a function definition of mpg that has two formal parameters of type int. If it finds such a function definition, C++ uses that function definition. C++ does not convert an int argument to a value of type double unless that is the only way it can find a matching function definition.

The mpg example illustrates one more point about overloading. You should not use the same function name for two unrelated functions. Such careless use of function names is certain to eventually produce confusion.

## SELF-TEST EXERCISES

- 24. Suppose you have two function definitions with the following function declarations:
`double score(double time, double distance);`
`int score(double points);`

Which function definition would be used in the following function call and why would it be the one used? (x is of type `double`.)

`final_score = score(x);`

- 25. Suppose you have two function definitions with the following function declarations:
`double the_answer(double data1, double data2);`
`double the_answer(double time, int count);`

Which function definition would be used in the following function call and why would it be the one used? (x and y are of type `double`.)

`x = the_answer(y, 6.0);`

- 26. Suppose you have two function definitions with the function declarations given in Self-Test Exercise 25. Which function definition would be used in the following function call and why would it be the one used?

`x = the_answer(5, 6);`

- 27. Suppose you have two function definitions with the function declarations given in Self-Test Exercise 25. Which function definition would be used in the following function call and why would it be the one used?

`x = the_answer(5, 6.0);`

- 28. This question has to do with the Programming Example “Revised Pizza-Buying Program.” Suppose the evil pizza parlor that is always trying to fool customers introduces a square pizza. Can you overload the function unitprice so that it can compute the price per square inch of a square pizza as well as the price per square inch of a round pizza? Why or why not?

- 29. Look at the program in Display 4.18. The main function contains the using directive:
`using namespace std;`

Why doesn’t the method unitprice contain this using directive?

## CHAPTER SUMMARY

- A good plan of attack for designing the algorithm for a program is to break down the task to be accomplished into a few subtasks, then decompose each subtask into smaller subtasks, and so forth until the subtasks are simple enough that they can easily be implemented as C++ code. This approach is called **top-down design**.

- A function that returns a value is like a small program. The arguments to the function serve as the input to this “small program” and the value returned is like the output of the “small program.”

- When a subtask for a program takes some values as input and produces a single value as its only result, then that subtask can be implemented as a function.

- A function should be defined so that it can be used as a black box. The programmer who uses the function should not need to know any details about how the function is coded. All the programmer should need to know is the function declaration and the accompanying comment that describes the value returned. This rule is sometimes called the **principle of procedural abstraction**.

- A variable that is declared in a function definition is said to be **local to the function**.

- Global named constants are declared using the `const` modifier. Declarations for global named constants are normally placed at the start of a program after the `#include` directives and before the function declarations.

- Call-by-value formal parameters (which are the only kind of formal parameter discussed in this chapter) are variables that are local to the function. Occasionally, it is useful to use a formal parameter as a local variable.

- When you have two or more function definitions for the same function name, that is called **overloading** the function name. When you overload a function name, the function definitions must have different numbers of formal parameters or some formal parameters of different types.

## Answers to Self-Test Exercises

| 1. | 4.0 | 4.0 | 8.0 |
| --- | --- | --- | --- |
| 8.0 | 8.0 | 1.21 | |
| 3 | 3 | 0 | |
| 3.0 | 3.5 | 3.5 | |
| 6.0 | 6.0 | 5.0 | |
| 5.0 | 4.5 | 4.5 | |
| 3 | 3.0 | 3.0 | |
