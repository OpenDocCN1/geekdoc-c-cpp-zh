
programs. For instance, most of the built-in mathematical functions return double type values. For example, sin(), cos(), tan(), and pow(). In order to force a function to return a non-integer value, the function header should explicitly have the appropriate return-type name specified. If the function call precedes its definition, its prototype should also specify the appropriate return-type. Let us now write a program to illustrate this fact.

## Program 7.6 To Illustrate Function Returning a Non-integer Value

```cpp
#include <iostream.h>
float largest (float, float);

int main(void)
{
    float a, b, c;

    cout << "Enter two float values " << endl;
    cin >> a >> b;
    c = largest(a, b);
    cout << "largest = " << c;

    return 0;
}

float largest(float f, float g)
{
    float l;
    l = f;
    if (g > f)
    l = g;
    return (l);
}
```

Input-Output:
Enter two float values
4.5
5.6
largest = 5.6

## Explanation

In Program 7.6, the function largest () is defined with two arguments of float type and is made to return value of type float. The purpose of the function is to find the largest of the two float values passed to it and return the result back to the calling program (main () in this case). Since the function is returning a value of float type (non-integer type), the function prototype starts with the keyword float. (function call precedes function definition). Similarly, the keyword float is used in the header of the function also while it is defined. These are to force the function to return a value of float type.

In the main (), two values of float type are read into the variables a and b. The function largest () is then called by passing a and b as the actual arguments as c = largest (a, b) . Note that since the function is returning a value, the function call is like a variable or a part of an expression. The value returned by the function largest () is assigned to the variable c in main () and it is displayed.

## Points to remember:

- Function prototype is defined to be the declaration of a function, which indicates the no. of arguments, their types and its return-type.
- Prototype for a function is mandatory if the function is defined after its call. However, it is optional if the call is made to the function after defining the function.
- When a function is made to return a value of non-integer type, it is expected to be assigned to a variable of the corresponding type to get the correct value returned by the function.

## 7.9 return Statement versus exit()

The function exit() is a built-in function available as part of C++ library. The common thing shared by both the return statement and the exit() is that both are used to exit the function in which they are used. But, the difference lies in where the control is then transferred to after the exit of their corresponding functions. The return statement causes the exit of the function in which it is enclosed and transfers the control to the calling function. But the exit() enclosed within a function, on its execution, terminates the entire program and the control is transferred to the underlying operating system itself.

To be able to use exit(), the program should include either stdlib.h or process.h header files. This is because, the prototype for the function is available in these files.

## Program 7.7 To Illustrate return Statement v/s exit()

```cpp
#include <iostream.h>
#include <process.h>
int fact(int);
int main(void)
{
    int n, f;
    cout << "Enter a number" << endl;
    cin >> n;
    f = fact(n);
    cout << "Factorial = " << f;
    return 0;
}
int fact(int n)
{
    int f = 1, i;
    if (n < 0)
    {
    cout << "The number entered is -ve " << endl;
    exit(0);
    }
    else
    {
   for(i = 1; i <= n; i++)
      f *= i;
   }
return(f);
}
```

### Input-Output:

### First Run:
Enter a number
-4
The number entered is -ve (The control goes to the operating system)

### Second Run:
Enter a number
5
Factorial = 120   (The control is transferred to the main())

## Explanation

In Program 7.7, if the number passed to the function `fact()` is negative, the entire program is terminated because the statement `exit(0);` gets executed and the control is transferred to the operating system. But if a positive integer is passed to the function `fact()`, its factorial is found out and the return statement in the function `fact()` on its execution returns the factorial value to the calling function (`main()`).

## 7.10 Recursion

Suppose `f1()`, `f2()` and `f3()` are three functions. The function `f1()` can call `f2()`, in turn, `f2()` can call `f3()`. Likewise, nesting of the function calls can be to any level depending on the requirement. There is one more possibility with regard to functions, which needs to be mentioned. That is, a function `f()` can call itself `f()`. The phenomenon of a function calling itself is called recursion. The function involved in the process is referred to as a **recursive function**.

There are a number of problems, the solutions of which can be expressed in terms of recursive steps. A solution to a problem is said to be expressible in terms of recursive steps if it can be expressed in terms of its subsolutions. These can be implemented by the use of recursive functions. When a recursive function is employed to solve these problems, care needs to be taken to see to it that the function does not call itself again at some point of time by which the solution for the problem has been arrived at. This is accomplished with the help of a **terminating condition**.

## Problem 1 Finding the factorial of a number 4.

### Solution:
Mathematically, factorial of 4 is denoted by 4!.

4! = 4 * 3!
   = 4 * 3 * 2!
   = 4 * 3 * 2 * 1!
   = 4 * 3 * 2 * 1
   = 24

In general, factorial of a number n denoted by n! can be written as:

```
n! = n * (n - 1)!
n! = n * (n - 1) * (n - 2)!
:
n! = n * (n - 1) * (n - 2) ... * 1!
n! = n * (n - 1) * (n - 2) ... * 0!
```

We know that factorial of 0 is 1. Thus, when n takes 0, we do not call the function fact() but simply return 1. This happens to be the terminating condition.

## Program 7.8 To Find Factorial of a Number

```cpp
#include <iostream.h>

int fact(int);
int main(void)
{
int n, f;
cout << "Enter a number" << endl;
cin >> n;
f = fact(n);
cout << "factorial = " << f;
return 0;
}

int fact(int n)
{
int f;
if (n == 0)
return (1);
else
f = n * fact(n - 1);
return f;
}
```

Input-Output:
Enter a number
5
factorial = 120

## Explanation

In Program 7.8, function `fact()` is defined with an argument of `int` type and is made to return a value of `int` type. The purpose of the function is to find the factorial of an integer number passed to it and to return the result back to the calling program [`main()` in this case].

Within the function `fact()`, the task of finding the factorial of n is expressed in terms of recursive steps. The function works as follows:

In the simplest case, if the value of n is 0, the function returns 1. That is, factorial of 0 is returned back to the `main()`.

If n > 0 then, as long as n > 0, `fact()` is called recursively by passing one less than the previous number. Once argument to `fact()` becomes 0 the function returns 1 to its calling function. In this case, the same function `fact()`, which had the argument as 1 [i.e., `fact(1)`]. Then the function `fact(1)` returns 1 to its calling function which once again is the `fact()` itself which had the argument as 2 [i.e., `fact(2)`]. Likewise each recently called function `fact()` returns the value it evaluates, to its calling `fact()` and ultimately, the `fact()` which was called by `main()` returns the factorial of the given number to the `main()`.

Suppose n = 4, the function call `fact(4)` in `main()` gives rise to the following sequence:

![](img/bc211b2924a9211e08d4110028fe6150_149_0.png)

The factorial of 4 = 24 is then collected by the variable `f` in the `main()`.

Suppose we want to find the sum of digits of an integer number, we can see that the task can be expressed in recursive steps as given in the following problem:

## Problem 2 To find the sum of the digits of 456.

### Solution:
If sum() is the function defined for this, then
sum(456) = 6 + sum(45)
       = 6 + 5 + sum(4)
       = 6 + 5 + 4 + sum(0)
       = 6 + 5 + 4 + 0
       = 15

In general, if sum() is to find the sum of digits of a number n:

sum(n) is expanded to n % 10 + sum(n/10) as long as the argument to sum() becomes 0. Once the argument becomes 0, sum(0) is replaced by 0. This becomes the terminating condition for the problem.
