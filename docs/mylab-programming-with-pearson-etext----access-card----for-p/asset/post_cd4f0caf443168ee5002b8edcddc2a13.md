
- 2. sqrt(x + y)
- pow(x, y + 7)
- sqrt(area + fudge)
- sqrt(time + tide)/nobody
- (-b + sqrt(b * b - 4 * a * c))/(2 * a)
- abs(x - y) or labs(x - y) or fabs(x - y)

- 3. //Computes the square root of 3.14159.
```cpp
#include <iostream>
#include <cmath> // provides sqrt and PI.
using namespace std;
int main()
{
    cout << "The square root of " << PI
         << sqrt(PI) << endl;
    return 0;
}
```

- 4. a. //To determine whether the compiler will tolerate
       //spaces before the # in the #include:
       #include <iostream>
       using namespace std;
       int main()
       {
         cout << "hello world" << endl;
         return 0;
       }
   b. //To determine if the compiler will allow spaces
      between the # and include in the #include:
      #include <iostream>
      using namespace std;
      //The rest of the program can be identical to the above.

- 5. Wow

- 6. The function declaration is:
```cpp
int sum(int n1, int n2, int n3);
//Returns the sum of n1, n2, and n3.
```

The function definition is:
```cpp
int sum(int n1, int n2, int n3)
{
    return (n1 + n2 + n3);
}
```

- 7. The function declaration is:
```cpp
double ave(int n1, double n2);
//Returns the average of n1 and n2.
```

The function definition is:
```cpp
double ave(int n1, double n2)
{
    return ((n1 + n2) / 2.0);
}
```

- 8. The function declaration is:
```cpp
char positive_test(double number);
//Returns 'P' if number is positive.
//Returns 'N' if number is negative or zero.
```

The function definition is:
```cpp
char positive_test(double number)
{
    if (number > 0)
        return 'P';
    else
        return 'N';
}
```

- 9. Suppose the function is defined with arguments, say param1 and param2.
The function is then called with corresponding arguments arg1 and arg2.
The values of the arguments are “plugged in” for the corresponding formal
parameters, arg1 into param1, arg2 into param2. The formal parameters are
then used in the function.

- 10. Predefined (library) functions usually require that you #include a header
file. For a programmer-defined function, the programmer puts the code
for the function either into the file with the main part of the program or in
another file to be compiled and linked to the main program.

- 11.
```cpp
bool in_order(int n1, int n2, int n3)
{
    return ((n1 <= n2) && (n2 <= n3));
}
```

- 12.
```cpp
bool even(int n)
{
    return ((n % 2) == 0);
}
```

```cpp
bool is_digit(char ch)
{
    return ('0' <= ch && ch <= '9');
}
```

```cpp
bool is_root_of(int root_candidate, int number)
{
    return (number == root_candidate * root_candidate);
}
```

The comment explains what value the function returns and gives any other information that you need to know in order to use the function.

The principle of procedural abstraction says that a function should be written so that it can be used as a black box. This means that the programmer who uses the function need not look at the body of the function definition to see how the function works. The function declaration and accompanying comment should be all the programmer needs to know in order to use the function.

When we say that the programmer who uses a function should be able to treat the function like a black box, we mean the programmer should not need to look at the body of the function definition to see how the function works. The function declaration and accompanying comment should be all the programmer needs to know in order to use the function.

In order to increase your confidence in your program, you should test it on input values for which you know the correct answers. Perhaps you can calculate the answers by some other means, such as pencil and paper or hand calculator.

Yes, the function would return the same value in either case, so the two definitions are black-box equivalent.

If you use a variable in a function definition, you should declare the variable in the body of the function definition.

Everything will be fine. The program will compile (assuming everything else is correct). The program will run (assuming that everything else is correct). The program will not generate an error message when run (assuming everything else is correct). The program will give the correct output (assuming everything else is correct).

The function will work fine: That is the entire answer, but here is some additional information. The formal parameter inches is a call-by-value parameter and, as discussed in the text, it is therefore a local variable. Thus, the value of the argument will not be changed.

- 23. The function declaration is:
```cpp
double read_filter();
//Reads a number from the keyboard. Returns the number
//read provided it is >= 0; otherwise returns zero.
```

The function definition is:
```cpp
//uses iostream
double read_filter()
{
    using namespace std;
    double value_read;
    cout << "Enter a number:\n";
    cin >> value_read;
    if (value_read >= 0)
        return value_read;
    else
        return 0.0;
}
```

- 24. The function call has only one argument, so it would use the function definition that has only one formal parameter.

- 25. The function call has two arguments of type double, so it would use the function corresponding to the function declaration with two arguments of type double (that is, the first function declaration).

- 26. The second argument is of type int and the first argument would be automatically converted to type double by C++ if needed, so it would use the function corresponding to the function declaration with the first argument of type double and the second argument of type int (that is, the second function declaration).

- 27. The second argument is of type double and the first argument would be automatically converted to type double by C++ if needed, so it would use the function corresponding to the function declaration with two arguments of type double (that is, the first function declaration).

- 28. This cannot be done (at least not in any nice way). The natural ways to represent a square and a round pizza are the same. Each is naturally represented as one number, which is the diameter for a round pizza and the length of a side for a square pizza. In either case the function unitprice would need to have one formal parameter of type double for the price and one formal parameter of type int for the size (either radius or side). Thus, the two function declarations would have the same number and types of formal parameters. (Specifically, they would both have one formal parameter of type `double` and one formal parameter of type `int`.) Thus, the compiler would not be able to decide which definition to use. You can still defeat this evil pizza parlor's strategy by defining two functions, but they will need to have different names.

- 29. The definition of `unitprice` does not do any input or output and so does not use the library `iostream`. In main we needed the `using` directive because `cin` and `cout` are defined in `iostream` and those definitions place `cin` and `cout` in the `std` namespace.

## PRACTICE PROGRAMS

Practice Programs can generally be solved with a short program that directly applies the programming principles presented in this chapter.

- 1. A liter is 0.264179 gallons. Write a program that will read in the number of liters of gasoline consumed by the user's car and the number of miles traveled by the car and will then output the number of miles per gallon the car delivered. Your program should allow the user to repeat this calculation as often as the user wishes. Define a function to compute the number of miles per gallon. Your program should use a globally defined constant for the number of liters per gallon.

- 2. Modify your program from Practice Program 1 so that it will take input data for two cars and output the number of miles per gallon delivered by each car. Your program will also announce which car has the best fuel efficiency (highest number of miles per gallon).

- 3. The price of stocks is sometimes given to the nearest eighth of a dollar; for example, 297/8 or 891/2. Write a program that computes the value of the user's holding of one stock. The program asks for the number of shares of stock owned, the whole-dollar portion of the price, and the fraction portion. The fraction portion is to be input as two `int` values, one for the numerator and one for the denominator. The program then outputs the value of the user's holdings. Your program should allow the user to repeat this calculation as often as the user wishes and will include a function definition that has three `int` arguments consisting of the whole-dollar portion of the price and the two integers that make up the fraction part. The function returns the price of one share of stock as a single number of type `double`.

- 4. Write a program to gauge the rate of inflation for the past year. The program asks for the price of an item (such as a hot dog or a 1-carat diamond) both one year ago and today. It estimates the inflation rate as the difference in price divided by the year-ago price. Your program should allow the user to repeat this calculation as often as the user wishes. Define a function to compute the rate of inflation. The inflation rate should be a value of type `double` giving the rate as a percent, for example 5.3 for 5.3 percent.
