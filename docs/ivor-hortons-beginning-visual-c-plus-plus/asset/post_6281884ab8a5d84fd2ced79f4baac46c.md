
This also initializes the variable to zero.

> NOTE Initialization of a static variable within a function only occurs the first time that the function is called. In fact, on the first call of a function, the static variable is created and initialized. It then continues to exist for the duration of program execution, and whatever value it contains when the function is exited is available when the function is next called.

## TRY IT OUT Using Static Variables in Functions

You can demonstrate how a static variable behaves in a function with the following simple example:

```cpp
// Ex5_14.cpp
// Using a static variable within a function
#include <iostream>
using std::cout;
using std::endl;

void record(void); // Function prototype, no arguments or return value

int main(void)
{
   record();

   for(int i = 0; i < 3; i++)
      record();

   cout << endl;
   return 0;
}

// A function that records how often it is called
void record(void)
{
   static int count(0);
   cout << endl << "This is the " << ++count;
   if((count > 3) && (count < 21)) // All this...
      cout << "th";
   else
      switch(count%10) // is just to get...
      {
         case 1: cout << "st";
            break;
         case 2: cout << "nd";
            break;
         case 3: cout << "rd";
            break;
         default: cout << "th"; // the right ending for...
      } // 1st, 2nd, 3rd, 4th, etc.
   cout << " time I have been called";
   return;
}
```

Our function here serves only to record the fact that it was called. If you build and execute it, you get this output:

This is the 1st time I have been called
This is the 2nd time I have been called
This is the 3rd time I have been called
This is the 4th time I have been called
This is the 5th time I have been called

## How It Works

You initialize the static variable count with 0 and increment it in the first output statement in the function. Because the increment operation is prefixed, the incremented value is displayed by the output statement. It will be 1 on the first call, 2 on the second, and so on. Because the variable count is static, it continues to exist and retain its value from one call of the function to the next.

The remainder of the function is concerned with working out when “st”, “nd”, “rd”, or “th” should be appended to the value of count that is displayed. It’s surprisingly irregular.

Note the return statement. Because the return type of the function is void, to include a value would cause a compiler error. You don’t actually need to put a return statement in this particular case, as running off the closing brace for the body of the function is equivalent to the return statement without a value. The program would compile and run without error even if you didn’t include the return.

## RECURSIVE FUNCTION CALLS

When a function contains a call to itself, it’s referred to as a recursive function. A recursive function call can also be indirect, where a function fun1 calls a function fun2, which, in turn, calls fun1.

Recursion may seem to be a recipe for an indefinite loop, and if you aren’t careful, it certainly can be. An indefinite loop will lock up your machine and require Ctrl+Alt+Del to end the program, which is always a nuisance. A prerequisite for avoiding an indefinite loop is that the function contains some means of stopping the process.

Unless you have come across the technique before, the sort of things to which recursion may be applied may not be obvious. In physics and mathematics, there are many things that can be thought of as involving recursion. A simple example is the factorial of an integer, which, for a given integer N, is the product 1x2x3...xN. This is very often the example given to show recursion in operation. Recursion can also be applied to the analysis of programs during the compilation process; however, you will look at something even simpler.

## TRY IT OUT A Recursive Function

At the start of this chapter (see Ex5_01.cpp), you produced a function to compute the integral power of a value; that is, to compute x^n. This is equivalent to x multiplied by itself n times. You can implement this as a recursive function as an elementary illustration of recursion in action. You can also improve the implementation of the function to deal with negative index values, where x^n is equivalent to 1/x^n.

![](img/285328c3dc38864544b261ce1963585c_327_0.png)

```cpp
// Ex5_15.cpp // based on Ex5_01.cpp
// A recursive version of x to the power n
// Include <iostream>
using std::cout;
using std::endl;

double power(double x, int n); // Function prototype

int main(void)
{
   double x(2.0); // Different x from that in function power
   double result(0.0);

   // Calculate x raised to powers -3 to +3 inclusive
   for(int index = -3 ; index<3 ; index++)
   cout << x << " to the power " << index << " is " << power(x, index) << endl;

   return 0;
}

// Recursive function to compute integral powers of a double value
// First argument is value, second argument is power index
double power(double x, int n)
{
   if(n < 0)
   {
      x = 1.0/x;
      n = -n;
   }
   if(n > 0)
      return x*power(x, n-1);
   else
      return 1.0;
}
```

The output from this program is:

```
2 to the power -3 is 0.125
2 to the power -2 is 0.25
2 to the power -1 is 0.5
2 to the power 0 is 1
2 to the power 1 is 2
2 to the power 2 is 4
2 to the power 3 is 8
```

## How It Works

The function now supports positive and negative powers of x, so the first action is to check whether the value for the power that x is to be raised to, n, is negative:

```
if(n < 0)
{
x = 1.0/x;
n = -n;
}
```

Supporting negative powers is easy; it just uses the fact that x^n can be evaluated as (1/x)^n. Thus, if n is negative, you set x to be 1.0/x and change the sign of n so it's positive.

The next if statement decides whether or not the power() function should call itself once more:

```
if(n > 0)
return x*power(x, n-1);
else
return 1.0;
```

The if statement provides for the value 1.0 being returned if n is zero, and in all other cases, it returns the result of the expression, x*power(x, n-1). This causes a further call to the function power() with the index value reduced by 1. Thus, the else clause in the if statement provides the essential mechanism necessary to avoid an indefinite sequence of recursive function calls.

Clearly, within the function power(), if the value of n is other than zero, a further call to the function power() occurs. In fact, for any given value of n other than 0, the function calls itself n times, ignoring the sign of n. The mechanism is illustrated in Figure 5-4, where the value 3 for the index argument is assumed.

![](img/285328c3dc38864544b261ce1963585c_329_0.png)

## FIGURE 5-4

As you see, the `power()` function is called a total of four times to generate x³, three of the calls being recursive where the function is calling itself.

## Using Recursion

Unless you have a problem that particularly lends itself to using recursive functions, or if you have no obvious alternative, it’s generally better to use a different approach, such as a loop. This is much more efficient than using recursive function calls. Think about what happens with our last example to evaluate a simple product, x*x* ... .xn times. On each call, the compiler generates copies of the two arguments to the function, and also has to keep track of the location of return to when each return is executed. It’s also necessary to arrange to save the contents of various registers in your computer so that they can be used within the function `power()`, and, of course, these need to be restored to their original state at each return from the function. With a quite modest depth of recursive call, the overhead can be considerably greater than if you use a loop.

This is not to say you should never use recursion. Where the problem suggests the use of recursive function calls as a solution, it can be an immensely powerful technique, greatly simplifying the code. You'll see an example where this is the case in the next chapter.

## C++/CLI PROGRAMMING

For the most part, functions in a C++/CLI program work in exactly the same way as in a native program. Of course, you deal in handles and tracking references when programming for the CLR, not native pointers and references, and that introduces some differences. There are a few other things that are a little different, so let's itemize them.

- Function parameters and return values in a CLR program can be value class types, tracking handles, tracking references, and interior pointers.
- When a parameter is an array, there is no need to have a separate parameter for the size of the array because C++/CLI arrays have the size built into the Length property.
- You cannot do address arithmetic with array parameters in a C++/CLI program as you can in a native C++ program, so you must always use array indexing.
- Returning a handle to memory you have allocated on the CLR heap is not a problem because the garbage collector takes care of releasing the memory when it is no longer in use.
- The mechanism for accepting a variable number of arguments in C++/CLI is different from the native C++ mechanism.
- Accessing command-line arguments in main() in a C++/CLI program is also different from the native C++ mechanism.

Let's look at the last two differences in more detail.

## Functions Accepting a Variable Number of Arguments

The C++/CLI language provides for a variable number of arguments by allowing you to specify the parameter list as an array with the array specification preceded by an ellipsis. Here's an example of a function with this parameter list:

```cpp
int sum(... array<int>^ args)
{
    // Code for sum
}
```

The sum() function here accepts any number of arguments of type int. To process the arguments, you just access the elements of the array args. Because it is a CLR array, the number of elements is recorded as its Length property, so you have no problem determining the number of arguments in the body of the function. This mechanism is also an improvement over the native C++ mechanism you saw earlier because it is type-safe. The arguments clearly have to be of type int to be accepted by this function. Let's try a variation on Ex5_11 to see the CLR mechanism working.
