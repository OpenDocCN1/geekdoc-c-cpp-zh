
WARNING! The exit() function unconditionally shuts down your program. Because it bypasses a program's normal logical flow, you should use it with caution.

## Checkpoint

- 24 What is the output of the following program?

```cpp
#include <iostream>
#include <cstdlib>
using namespace std;
void showVals(double, double);
int main()
{
   double x = 1.2, y = 4.5;
   showVals(x, y);
   return 0;
}
void showVals(double p1, double p2)
{
   cout << p1 << endl;
   exit(0);
   cout << p2 << endl;
}
```

- 25 What is the output of the following program?

```cpp
#include <iostream>
using namespace std;
int manip(int);
int manip(int, int);
int manip(int, double);
int main()
{
   int x = 2, y = 4, z;
   double a = 3.1;
   z = manip(x) + manip(x, y) + manip(y, a);
   cout << z << endl;
   return 0;
}
int manip(int val)
{
   return val + val * 2;
}
int manip(int val1, int val2)
{
   return (val1 + val2) * 2;
}
int manip(int val1, double val2)
{
   return val1 * static_cast<int>(val2);
}
```

## Stubs and Drivers

Stubs and drivers are very helpful tools for testing and debugging programs that use functions. They allow you to test the individual functions in a program, in isolation from the parts of the program that call the functions.

A stub is a dummy function that is called instead of the actual function it represents. It usually displays a test message acknowledging that it was called, and nothing more. For example, if a stub were used for the showFees function in Program 10 (the modular health club membership program), it might look like this:

```
void showFees(double memberRate, int months)
{
    cout << "The showFees function was called with "
         << "the following arguments:\n"
         << "memberRate: " << memberRate << endl
         << "months: " << months << endl;
}
```

The following is an example output of the program if it were run with the stub instead of the actual showFees function. (A version of the health club program using this stub function is available from the chapter’s companion Web site at www.pearsonhighered.com/gaddis. The program is named HealthClubWithStub.cpp.)

```
Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 1 [Enter]
For how many months? 4 [Enter]
The showFees function was called with the following arguments:
memberRate: 40.00
months: 4

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 4 [Enter]
```

As you can see, by replacing an actual function with a stub, you can concentrate your testing efforts on the parts of the program that call the function. Primarily, the stub allows you to determine whether your program is calling a function when you expect it to, and to confirm that valid values are being passed to the function. If the stub represents a function that returns a value, then the stub should return a test value. This helps you confirm that the return value is being handled properly. When the parts of the program that call a function are debugged to your satisfaction, you can move on to testing and debugging the actual functions themselves. This is where drivers become useful.

A driver is a program that tests a function by simply calling it. If the function accepts arguments, the driver passes test data. If the function returns a value, the driver displays the return value on the screen. This allows you to see how the function performs in isolation from the rest of the program it will eventually be part of. Program 30 shows a driver for testing the showFees function in the health club membership program.

## Program 30

```
// This program is a driver for testing the showFees function.
#include <iostream>
using namespace std;

// Prototype
void showFees(double, int);

int main()
{
   // Constants for membership rates
   const double ADULT = 40.0;
   const double SENIOR = 30.0;
   const double CHILD = 20.0;

   // Perform a test for adult membership.
   cout << "Testing an adult membership...\n"
        << "Calling the showFees function with arguments "
        << ADULT << " and 10.\n";
   showFees(ADULT, 10);

   // Perform a test for senior citizen membership.
   cout << "Testing a senior citizen membership...\n"
        << "Calling the showFees function with arguments "
        << SENIOR << " and 10.\n";
   showFees(SENIOR, 10);

   // Perform a test for child membership.
   cout << "Testing a child membership...\n"
        << "Calling the showFees function with arguments "
        << CHILD << " and 10.\n";
   showFees(CHILD, 10);
   return 0;
}

//******************************************************************
// Definition of function showFees. The memberRate parameter holds *
// the monthly membership rate and the months parameter holds the *
// number of months. The function displays the total charges. *
//******************************************************************

void showFees(double memberRate, int months)
{
   cout << "The total charges are $"
        << (memberRate * months) << endl;
}
```

## Program Output

```
Testing an adult membership...
Calling the showFees function with arguments 40 and 10.
The total charges are $400
Testing a senior citizen membership...
Calling the showFees function with arguments 30 and 10.
The total charges are $300
Testing a child membership...
Calling the showFees function with arguments 20 and 10.
The total charges are $200
```

As shown in Program 30, a driver can be used to thoroughly test a function. It can repeatedly call the function with different test values as arguments. When the function performs as desired, it can be placed into the actual program it will be part of.

Case Study: See High Adventure Travel Agency Part 1 Case Study on the chapter's companion Web site at www.pearsonhighered.com/gaddis.

## Review Questions and Exercises

### Short Answer

- 1. Why do local variables lose their values between calls to the function in which they are defined?
- 2. What is the difference between an argument and a parameter variable?
- 3. Where do you define a parameter variable?
- 4. If you are writing a function that accepts an argument and you want to make sure the function cannot change the value of the argument, what do you do?
- 5. When a function accepts multiple arguments, does it matter in what order the arguments are passed?
- 6. How do you return a value from a function?
- 7. What is the advantage of breaking your application's code into several small procedures?
- 8. How would a static local variable be useful?
- 9. Give an example where passing an argument by reference would be useful.

### Fill-in-the-Blank

- 10. The ________ is the part of a function definition that shows the function name, return type, and parameter list.
- 11. If a function doesn't return a value, the word ________ will appear as its return type.
- 12. Either a function's ________ or its ________ must precede all calls to the function.
- 13. Values that are sent into a function are called ________.
- 14. Special variables that hold copies of function arguments are called _______.
- 15. When only a copy of an argument is passed to a function, it is said to be passed by _______.
- 16. A(n) _______ eliminates the need to place a function definition before all calls to the function.
- 17. A(n) _______ variable is defined inside a function and is not accessible outside the function.
- 18. _______ variables are defined outside all functions and are accessible to any function within their scope.
- 19. _______ variables provide an easy way to share large amounts of data among all the functions in a program.
- 20. Unless you explicitly initialize global variables, they are automatically initialized to _______.
- 21. If a function has a local variable with the same name as a global variable, only the _______ variable can be seen by the function.
- 22. _______ local variables retain their value between function calls.
- 23. The _______ statement causes a function to end immediately.
- 24. The _______ arguments are passed to parameters automatically if no argument is provided in the function call.
- 25. When a function uses a mixture of parameters with and without default arguments, the parameters with default arguments must be defined _______.
- 26. The value of a default argument must be a(n) _______.
- 27. When used as parameters, _______ variables allow a function to access the parameter's original argument.
- 28. Reference variables are defined like regular variables, except there is a(n) _______ in front of the name.
- 29. Reference variables allow arguments to be passed by _______.
- 30. The _______ function causes a program to terminate.
- 31. Two or more functions may have the same name, as long as their _______ are different.

### Algorithm Workbench

- 32. Examine the following function header, then write an example call to the function.

```
void showValue(int quantity)
```

- 33. The following statement calls a function named half. The half function returns a value that is half that of the argument. Write the function.

```
result = half(number);
```

- 34. A program contains the following function.

```
int cube(int num)
{
    return num * num * num;
}
```
